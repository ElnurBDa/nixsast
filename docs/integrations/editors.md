# Editors (`nixsast lsp`)

`nixsast lsp` is a language server on stdin and stdout, built into the main binary ([ADR-0007](../decisions/0007-output-formats-and-integrations.md) §3, [architecture.md](../design/architecture.md) §4.8). Run it next to `nil` or `nixd`. It only adds security diagnostics, hovers and suppression quickfixes; it doesn't do completion or formatting.

> [!WARNING]
> **None of the recipes below has been tried in a real editor.** They follow each editor's documented configuration format and the [editor-integration research](../research/04-product/editor-integration.md). The server is tested only through a protocol harness (`crates/nixsast-lsp/tests/lsp.rs`) and over real stdio (`crates/nixsast-cli/tests/lsp_stdio.rs`). Please report what works.

## What it does

| Tier | When | What | Default |
|---|---|---|---|
| 1 | Open, edit (50 ms debounce) | Source rules and inline suppressions on the open buffer, in process | On |
| 2 | Save, startup, watched-file change (500 ms debounce) | `nixsast scan --mode sandboxed-eval` as a child process (bubblewrap sandbox, Linux). Its findings for workspace files are merged in | **Off.** Opt in, and the workspace must be trusted |
| 3 | `flake.lock` / `nixsast.toml` / `nixsast-waivers.yaml` change | Re-run tiers 1 and 2 | When the client supports dynamic file-watch registration |

- **Diagnostics:** code = rule ID, linked to the rule's documentation, with the slug in the message. An unused `# nixsast-ignore` is tagged *unnecessary*, so editors dim it.
- **Quickfixes:**
  - *Suppress here* inserts `# nixsast-ignore: <ID> reason: TODO …` above the binding, or after it on the same line. It is offered only if applying it really suppresses the finding.
  - *Suppress in this file* inserts `# nixsast-ignore-file:` at the top.
  - Replace the `TODO` reason before committing (see the [finding model](../design/finding-model.md) §7.1).
- **Hover:** rule title, severity, remediation, control IDs and CWE.
- **Position encodings:** UTF-8 when the client offers it, otherwise UTF-16.

## `nixsast.toml`

The server reads the workspace's `nixsast.toml` exactly as `nixsast scan <workspace>` does: same upward discovery (stopping at the repository root), same validation, and the same code (`nixsast_policy::pass`). So the editor agrees with the CLI on:

- rule selection (`select` / `extend-select`, tiers);
- `[rules.severity]`, `per-path-ignores` and `rules.ignore`;
- `[suppression_policy]`: forbidden rules, required reasons, `allow_inline`;
- `[profiles] default`.

The workspace's `nixsast-waivers.yaml` is found and validated the same way (upward only inside a repository) and applied to Tier 1 findings, so a waived finding is not shown, as in `nixsast scan`. An invalid waiver file makes the CLI stop with exit 2; the editor warns and applies no waivers. The baseline is not applied in the editor: `nixsast scan` reads it only from `--baseline`.

Forbidden rules, and every rule when `allow_inline = false`, get no suppression quickfix. Changes are picked up when the file changes on disk (watched file) or is saved in the editor. An invalid file makes the CLI stop with exit 2; the editor instead shows a warning and keeps working on the built-in defaults. Tier 2 (`nixsast scan`) reads the file itself, so per-target profiles and `network_perimeter` apply to evaluated findings too.

## Initialization options

Every editor passes these under `initializationOptions` (named `init_options`, `config` or `initialization_options` in individual editors):

```json
{
  "nixsast": {
    "eval": "off",
    "workspaceTrusted": false,
    "debounceMs": 50,
    "evalTimeoutSecs": 1200
  }
}
```

- **`eval`:** `"sandboxed"` enables Tier 2, but only together with **`workspaceTrusted: true`**. Set that only for workspaces you trust: evaluation pre-fetches the flake's inputs over the network (inside the sandbox). Without trust the server says so and stays at Tier 1.
- **`profiles`:** context profiles for severity ([finding model](../design/finding-model.md) §4). Like `--profile`, it overrides `[profiles] default` from `nixsast.toml`. Without either, the profile is `server`.
- **`evalTimeoutSecs`:** the server kills the Tier 2 worker after this long. The worker runs `nixsast scan` with the same [limits per scan](README.md#limits-per-scan) as the command line (`--max-eval-targets 1000`, lowered by the workspace's `nixsast.toml`), and with `--eval-budget` set to 90 % of this timeout when that is below the `2h` default (1080 s for the default 1200 s). A slow workspace then ends with partial results, the targets not reached reported as skipped, instead of a killed worker with none.

## Neovim 0.11+ (untested)

```lua
vim.lsp.config('nixsast', {
  cmd = { 'nixsast', 'lsp' },
  filetypes = { 'nix' },
  root_markers = { 'flake.nix', '.git' },
  init_options = { nixsast = { eval = 'off' } },
})
vim.lsp.enable('nixsast')   -- alongside vim.lsp.enable('nil_ls') or 'nixd'
```

## Helix (untested)

`languages.toml`. Keep `nil` or `nixd` for everything else, and let `nixsast` provide only its features:

```toml
[language-server.nixsast]
command = "nixsast"
args = ["lsp"]
config = { nixsast = { eval = "off" } }

[[language]]
name = "nix"
language-servers = [
  "nil",
  { name = "nixsast", only-features = ["diagnostics", "code-action", "hover"] },
]
```

## Emacs (untested)

**lsp-mode** runs it as an add-on server next to `nil` or `nixd`:

```elisp
(with-eval-after-load 'lsp-mode
  (lsp-register-client
   (make-lsp-client
    :new-connection (lsp-stdio-connection '("nixsast" "lsp"))
    :activation-fn (lsp-activate-on "nix")
    :server-id 'nixsast
    :add-on? t
    :initialization-options (lambda () '(:nixsast (:eval "off"))))))
```

**eglot** starts one server per major mode. Use a multiplexer such as `rass` (rassumfrassum) to combine `nil` or `nixd` with `nixsast lsp`, as the research suggests. Configure it as its documentation describes; no recipe is given here.

## VS Code (untested; no extension yet)

There is no NixSAST extension yet. Any generic LSP client extension can launch `nixsast lsp` for the `nix` language and pass the initialization options above. Map VS Code's Workspace Trust to `workspaceTrusted`, and never set it to `true` for a restricted window.

## Zed (untested; needs an extension)

Zed registers language servers through extensions, and none exists for NixSAST yet. Once one does, the usual `lsp` settings apply:

```json
{
  "lsp": {
    "nixsast": {
      "binary": { "path": "nixsast", "arguments": ["lsp"] },
      "initialization_options": { "nixsast": { "eval": "off" } }
    }
  }
}
```

## Not done yet

- *Deprecated* tags for renamed or removed options (needs the option churn map, M3). Directives that use a deprecated rule alias already get a *Deprecated* hint.
- `source.fixAll` (no rule has a safe automatic fix yet).
- Pull diagnostics.
- Large files are slow: Tier 1 takes about 32 ms on a 40 KB module and about 124 ms on a 165 KB one, mostly in parsing. Typical files take about 2 ms.
- Tier 2 runs a full scan of the workspace, so each save pre-fetches inputs again. Caching the job store between runs is the next step.
