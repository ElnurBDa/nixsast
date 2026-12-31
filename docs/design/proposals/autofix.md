---
title: rustc-tiered CST autofix (M3.2)
status: proposed
date: 2026-12-29
nixpkgs_ref: nixos-26.11@a70507a5bf7d
---

# rustc-tiered CST autofix (M3.2)

> **Status: proposed (2026-12-29).** The maintainer approved roadmap item M3.2 on 2026-12-29 with the instruction "design note first, then a few rules". This note is that design. The first ten literal fixes are implemented as described here (see [§10](#10-implementation-2026-12-29)). The [open questions](#11-open-questions-for-the-maintainer) are still open. Where this note narrows the living specs, the specs win until the maintainer accepts it: [finding-model.md](../finding-model.md) §8 (applicability), §9.1 (CLI), [rule-format.md](../rule-format.md) §2.1 item 6 and §5 (fixtures), and [architecture.md](../architecture.md) §4.2 (round-trip invariant), §4.8 and §5 (threat-model row "Artifact/path traversal in SARIF & autofix").

## TL;DR

- **Tiers.** The fix tiers are `rustc`'s `MachineApplicable`, `MaybeIncorrect`, `HasPlaceholders` and `Unspecified`. `--fix` applies only `MachineApplicable`. `--fix --unsafe-fixes` also applies `MaybeIncorrect`. The other two tiers are never applied.
- **Effective tier.** A fix's tier is the more conservative of its own rating and the rule's registry `applicability`. A fix can lower the registry's rating, never raise it.
- **Edits.** A fix replaces **one literal** in the binding that provenance named, after `mkForce`, `mkDefault`, `mkIf`, `mkOverride` and parentheses. It edits the lossless rnix CST text and nothing else. If the value is computed (a `let` variable, a function, an interpolation, `inherit`) or is not the expected bad value, there is no fix.
- **Application.** Edits run bottom-up. Overlapping edits go to the next pass. Each file is verified after editing: it must round-trip, have no new syntax errors, and leave every byte outside the edits unchanged. The fixed binding must now hold the new literal.
- **Rescan.** After writing, the whole scan runs again in the same mode. This repeats until no fix is planned, at most 4 passes. If a fixed finding is still reported at the same binding, its file is restored and the run exits `2`.
- **Where fixes apply.** Only active `user_config` findings with a span in a `.nix` file that this scan discovered and parsed. That excludes suppressed or baselined findings, and bindings that another target suppresses. It also excludes upstream defaults, third-party modules, generated files, `flake.lock`, symlinks, hard links and anything outside the scan root.
- **Writes.** Every write repeats `check_output_path`'s checks and then writes atomically.
- **Secret safety.** Replacements are constants from the fix table. A fix never copies text from the file, the finding or an evaluated value. `--diff` output goes through the secret scrubber.
- **First rules.** Ten literal flips, all with option paths checked at `nixos-26.11@a70507a5bf7d`. Two are `MachineApplicable`: `NXS-DAEM-006` and `NXS-DAEM-008`. Eight are `MaybeIncorrect`, including `NXS-SSH-004` and `NXS-DAEM-004`, which the registry rates `MachineApplicable` (open question 1).

## 1. Applicability tiers

The four levels follow `rustc_lint_defs::Applicability`. Their meaning and CLI behavior are as in [finding-model.md](../finding-model.md) §8 `[R]` [2]. This note adds the criterion that decides between the first two levels for a security fix.

| Tier | NixSAST criterion | `--fix` | `--fix --unsafe-fixes` | LSP (later, §5.6) |
|---|---|---|---|---|
| `MachineApplicable` | Meets **all** of: (1) one literal becomes a constant literal of the same type; (2) the new value is the upstream default, or behaves like it; (3) it cannot take access away from anyone: SSH or console login, sudo or doas, network reachability, boot-time recovery, remote deployment; (4) anything it breaks fails loudly at evaluation or build time, before activation, and the user can undo it with a command-line option | applied | applied | quick fix; in `source.fixAll` |
| `MaybeIncorrect` | A valid edit that breaks one of (2)–(4): it can lock someone out, or change what a working configuration does at runtime | listed, not applied | applied | quick fix, labeled "may change behavior"; not in `source.fixAll` |
| `HasPlaceholders` | Needs a human value (a secret file path, a key, a host) | never | never | snippet only |
| `Unspecified` | Manual or architectural remediation (rotate a key, design a firewall) | never | never | documentation only |

**Effective tier.** `effective = min(fix tier, registry applicability)`, ordered `MachineApplicable > MaybeIncorrect > HasPlaceholders > Unspecified`. The registry (`mvp-rules.yaml` and the rule's `remediation.applicability`) rates the rule's remediation. The fix declaration rates this particular edit. So a fix can only make its rule more conservative. A unit test fails if a fix declares `HasPlaceholders` or `Unspecified` (such a fix would never run), or names a rule that is not in the manifest.

## 2. CLI

[finding-model.md](../finding-model.md) §9.1 is the authoritative CLI contract and lists the fix controls as **flags of `nixsast scan`**. [architecture.md](../architecture.md) §4.8 mentions a `nixsast fix` subcommand. This note follows §9.1; whether to add `nixsast fix` as an alias is open question 3.

| Flag | Effect |
|---|---|
| `--fix` | Apply the planned `MachineApplicable` fixes, rescan (§3.4), and report the findings that remain. List the fixes that need `--unsafe-fixes` without applying them |
| `--unsafe-fixes` | Also plan `MaybeIncorrect` fixes. Needs `--fix`, `--dry-run` or `--diff` |
| `--dry-run` | Plan, list each fix on stderr (`would fix <ID> at <file>:<line>: <option> <from> → <to> [<tier>]`) and print the report as usual. Write no source file |
| `--diff` | Plan and print a unified diff of the planned edits on stdout, with no source write and no report on stdout. `--output` and `--report` still write the report. Diff lines go through the secret scrubber (§6.3), so the diff is for review and may not apply with `patch` |

Rules for combinations:

- **Exit codes.** The contract is unchanged ([finding-model.md](../finding-model.md) §9.2), applied to the **final** scan. `--fix` exits `1` only for findings that are left after fixing. `--dry-run` and `--diff` change nothing, so they exit like a plain scan.
- **Exit `2` cases.** `--fix` exits `2` when a fix fails verification (its file is restored, §3.4) or writing a file fails with an I/O error. A file that the safety checks of §4.3 refuse is skipped with a note, and its findings stay in the report.
- **Refused combinations (exit `2`).** `--fix` with `--eval-json`: a snapshot describes the configuration before the fix, so the rescan cannot verify anything (`--diff` and `--dry-run` work). `--fix` with `--create-baseline` or `--prune-baseline`: a baseline written in a run that changes the sources would describe neither the old state nor the new one.
- **Other flags.** Every scan flag (mode, selection, profiles, `--fail-on`, `--strict`, `--source-fallback`) applies to every pass.

No dirty-tree check: unlike `cargo fix`, `--fix` does not refuse uncommitted changes `[R]` [3]. That check would need `git status`, and Git runs repository-configured commands (`core.fsmonitor`), so NixSAST would execute code from the repository it scans. The guard instead is edit size (single literals), `--diff` for review, and the content check before each write (§4.3). Open question 10.

## 3. Edit mechanics

### 3.1 Edit engine (`nixsast-syntax::edit`)

- **Edits.** An edit is `TextEdit { range, replacement }`, a byte range of the file text, which is exactly `root.syntax().text()` (round-trip invariant, [architecture.md](../architecture.md) §4.2).
- **`select_non_overlapping`.**
  - It drops duplicate edits: the same range and replacement, which happens when several targets share a binding.
  - It accepts edits in source order and **defers** any edit that overlaps an accepted one to the next pass. Two insertions at the same offset also count as overlapping.
  - It never merges edits.
- **`apply`.** It applies the accepted edits **bottom-up**, from the highest start offset down, so earlier offsets stay valid. It refuses an overlap, an out-of-range edit, and a range that is not on character boundaries.
- **`verify`.** It checks the edited text, for the file as a whole:
  - the edited text passes the same adversarial-input guard as a scanned file (`Limits::CLI`);
  - the new tree round-trips (`syntax().to_string() == text`);
  - it has no more parse errors than the original;
  - every byte outside the edited ranges is unchanged.

### 3.2 Planner (`nixsast-policy::autofix`)

For each candidate finding (§4.1), the planner parses the text that the scan read, on a parser thread, and then:

1. **Find the binding.** It takes the binding whose entry range equals the finding's span (`location.span.start_byte..end_byte`, the entry `path = value;` that provenance named). That is a binding of the file or of an inline module in it (`FileSyntax::inline_module_bindings`). Its unquoted attribute path must be one of the fix's option paths. No such binding means no fix. This happens, for example, when a `nix.settings` key comes from a `nix.extraOptions` line and provenance points at `nix.extraOptions`.
2. **Find the literal.** It strips the module-system wrappers (`unwrap_modifiers`: `mkForce`, `mkDefault`, `mkOverride`, `mkIf`, `mkBefore`, …) and parentheses. The rest must be a literal (`true`, `false`, `null`, or a string without interpolation) equal to one of the fix's `from` values. Anything else is **computed** and gets no fix: a `let` variable, `cfg.x`, a function call, `"${x}"`, `inherit`.
3. **Emit the edit.** It replaces only the literal node's range. Wrappers, comments and layout stay as written, so `lib.mkForce false` becomes `lib.mkForce true` and the definition keeps its priority. A string keeps its delimiters (`"…"` or `''…''`).

After `verify`, the planner runs once more on the edited text. Every fixed binding must now hold the replacement literal, and planning again must produce no edit there. This is the per-file "rescan to zero", and it also checks idempotence.

### 3.3 Overlaps

The first ten fixes each edit one literal of one option, so two of them can overlap only if two rules targeted the same literal. No rule pair does that today. Duplicates (the same edit from several targets) are merged. Real overlaps are deferred, not merged, because a merged edit would be one that no rule proposed.

### 3.4 Passes and rescan-to-zero

```
scan → plan → (dry-run / diff: print, stop)
     → write → scan again → verify the previous pass → plan → …
```

- **Pass.** One pass plans the fixes of every file and writes them through §4.3. Then the **whole scan** runs again with the same flags. In evaluation mode that means a new pre-fetch and evaluation; open question 9 covers the cost.
- **Verification.** For each fix of the previous pass, the new scan must not report an active finding of that rule, on that option path, at that file and line. If one is still there, the fix is wrong for this configuration (for example, provenance named a binding that is not the effective definition). The run then:
  1. restores that file to its original text, if the file still holds what NixSAST wrote;
  2. prints an error naming the fix;
  3. exits `2` and writes no report, as for any fatal error.
- **Next pass.** A finding that moved to another binding (a second definition now wins) is progress: the next pass may fix it.
- **Iteration cap.** At most **4** passes. A plan that is still not empty after the fourth pass ends the run with a note (`stopped after 4 fix passes; N fixable findings remain`). The exit code follows the findings, as for any other remaining finding.
- **Convergence.** A pass can never plan the same binding twice, because its literal has changed. The cap therefore only matters for chains of deferred overlaps.

## 4. Where a fix may apply

### 4.1 Candidate findings

A finding is a fix candidate only if **all** of these hold:

| Condition | Why |
|---|---|
| A fix is declared for its rule **and** its `location.option_path` | e.g. `NXS-AUTH-001`'s `security.sudo.wheelNeedsPassword` finding has a fix, its `security.sudo.extraRules` (NOPASSWD) finding has none |
| The finding is active (`Finding::is_active`): not suppressed inline, by `nixsast.toml`, by a waiver, by the baseline, or by a context profile (`applicable: false`) | "Never auto-fix suppressed or baselined pairs" ([finding-model.md](../finding-model.md) §8) |
| No **suppressed** finding of the same rule has the same file and span | One binding feeds every target that imports the file. Fixing it for host A would also change host B, where someone waived it |
| `origin` is `user_config`, with `file` and a span that has byte offsets | Upstream defaults (`nixpkgs_default`) have no user binding to edit; third-party modules belong to their authors; `companion_file` is not Nix |
| `file` is one of the `.nix` files this scan discovered and parsed | Discovery never follows symlinks and skips build outputs, nested repositories and files over the size limit. `flake.lock` is never a candidate |
| `evidence.override_chain` is empty | Several definitions won at the same priority. Changing one of them turns a merge of equal values into a "conflicting definition values" error |
| The file is not generated: its first 1 KiB has neither `@generated` nor "generated" together with "do not edit" or "do not modify" | `nixos-generate-config`'s `hardware-configuration.nix` says it "may be overwritten by future invocations". Checked by the planner, which has the text (`Refusal::Generated`) |

### 4.2 Evaluated findings and the source

- **The defining line.** An eval finding locates its value through provenance ([architecture.md](../architecture.md) §4.5). `location.span` is the entry of the binding that defines the effective value (`BindingSite.span`, the same `entry` range the normalizer records). The planner finds that binding again in the same text, by range and option path (§3.2 step 1).
- **Ancestor and anchor spans.** Provenance can fall back to an ancestor binding (`services.openssh.settings = cfg;`) or a user anchor (`user_anchor` of an upstream default). Neither entry is a binding of the fix's option, so neither gets a fix.
- **Literal vs. computed.** The evaluated value only decides that the rule fires. The edit is decided by the source: the literal written at that binding must be one of the fix's `from` values. A computed value (`PermitRootLogin = if cfg.debug then "yes" else "no";`) gets no fix, even when it evaluates to `"yes"`. NixSAST would have to choose which branch to change.
- **Renamed options.** A binding of a verified rename (`services.openssh.permitRootLogin`, `mkRenamedOptionModule`) is accepted as an alias path of the fix. The edit keeps the old name: migrating names is a separate fix (open question 8).
- **Source-literal fallback findings** (ADR-0009, `--source-fallback`) carry the span of the literal binding they came from, so the same planner fixes them. They have no override chain (§4.1), but the fallback already drops a literal that another file's stronger literal overrides. Open question 5 asks whether low-confidence findings should be fixable at all. The two modes disagree on one edge case. A file under an in-repository `path:` flake input (`path:./third-party-mod`) is `third_party_module` in evaluation, so it is not fixed there. To the fallback it is a plain repository file, so it is fixed.

### 4.3 Writing a file

The writer in `crates/nixsast-cli/src/fix.rs` refuses a file unless every check passes, and runs the checks again for each pass:

1. The path is relative and has only normal components (no `..`, no root).
2. `check_output_path`'s rules ([architecture.md](../architecture.md) §5, "Output written through a planted symlink"): the file is not a symlink and is a regular file, and no directory on the way inside the scanned tree is a symlink.
3. The canonical path equals the lexical path under the canonical root, so no symlink sits anywhere between the root and the file and the file is inside the root. This is `discover_files`' containment test.
4. The file has one hard link (`nlink == 1`). Otherwise the edit would also reach a link outside the repository.
5. The content is byte-identical to the text the plan was made from. Otherwise: "changed since the scan", skipped with a note.
6. Atomic replacement:
   - a temporary file is created next to the target with `create_new` (`O_EXCL`; a planted name fails, and is never followed) and given the target's permission bits;
   - it is written and synced, then `rename`d over the target. `rename` replaces a directory entry and never follows a symlink that appears after the checks.

The language server will apply edits to the editor's buffer through `WorkspaceEdit` and never write files itself (§5.6).

## 5. Interactions

### 5.1 Suppressions

Inline `ignore` or `expect`, `nixsast.toml` `per-path-ignores` or `rules.ignore`, waivers, the baseline and context profiles all make a finding inactive. Inactive findings are never fixed (§4.1), and they also block a fix of the same rule at the same binding for other targets.

Two cases stay outside the planner:

- An expired waiver or an unused directive (`NXS-META-001`, `NXS-META-004`) does not suppress, so the finding it fails to cover is fixable.
- Removing an unused directive (`NXS-META-001`'s "auto-removable via `--fix`", [finding-model.md](../finding-model.md) §7) is a different edit, a comment deletion. It is **not** in this phase: an evaluation that is partial for one host can make a directive look unused. See §9.

### 5.2 Baselines and waivers

A baselined finding is suppressed, so it is never fixed. Fixing a finding removes its primary fingerprint. If that finding was in a baseline (it cannot be, since baselined findings are not fixed) or a waiver named it, the entry becomes stale. `--prune-baseline` and `NXS-META-004`'s reporting already handle that. `--fix` refuses `--create-baseline` and `--prune-baseline` (§2).

### 5.3 Fingerprints and reports

The report of a `--fix` run is the final scan's report, so it contains no fixed findings. The report formats do not change in this phase. JSON `remediation.edits` and SARIF `results[].fixes[]` ([finding-model.md](../finding-model.md) §11) stay empty, because filling them in every scan changes every golden report. Open question 6.

### 5.4 Profiles

The planner applies the same fix whatever the profile, because one binding serves every target. A profile that makes the rule not applicable (`installer` for `NXS-SSH-001`) suppresses the finding for that target. That suppression then blocks the fix for every target sharing the binding (§4.1).

### 5.5 Eval status

Partial evaluation does not stop fixing. The findings of the targets that were evaluated are real, and a target that failed simply contributes none. The rescan has the same status, and exit `3` follows ADR-0008.

### 5.6 Language server (later)

Not implemented in this phase. The design for M2.1 follow-up:

- **Code actions.** A `quickfix` code action for each diagnostic with a planned edit, computed with the same planner on the editor's buffer and verified the same way (§3.1). `MachineApplicable` fixes are `isPreferred` and part of `source.fixAll.nixsast`. `MaybeIncorrect` fixes are offered as "(may change behavior)" and never part of `source.fixAll`.
- **Tiers.** Tier 1 has source findings only. Fixes for eval findings appear once Tier 2 has evaluated, and only while the buffer still has the text that evaluation saw.
- **Writes.** The server sends a `WorkspaceEdit`. The editor applies it to the buffer, so the server never writes a file.

## 6. Declaring a fix

### 6.1 Now: a table in `nixsast-policy`

The rule-metadata format has no field that can hold a fix:

- `RuleMetadata` and `Remediation` are `deny_unknown_fields`;
- `remediation.edits` is per finding (`FixEdit { file, span, replacement }`), not a template;
- `fix_paths` has no value mapping.

The first fixes are therefore a small Rust table, `nixsast_policy::autofix::FIXES`. Each entry has:

- a rule ID;
- option paths (canonical first, then verified renames);
- rewrites (`from` literal → `to` literal);
- the fix's own tier;
- a one-line reason.

Unit tests check every entry against the manifest. The rule must exist, the canonical path must be one of the rule's `options`, the tier must be `MachineApplicable` or `MaybeIncorrect`, and a `to` string must need no escaping. A `FixSpec` holds data only, no code: the planner is the only code that turns one into an edit.

### 6.2 Later: metadata templates (proposed schema change)

Once the rule-metadata schema work (D2/D4) has landed, the same data can move into `metadata.yaml` as a separate, ordered schema commit (open question 4):

```yaml
remediation:
  # … summary, rationale, applicability as today …
  fix:
    kind: replace-literal         # the only kind for now
    option: services.openssh.settings.PermitRootLogin
    aliases: [services.openssh.permitRootLogin]
    rewrite:
      - { from: "yes", to: "prohibit-password" }
    applicability: MaybeIncorrect # may only lower remediation.applicability
```

`build_manifest.py` compiles the block into the manifest, and the planner reads it instead of the table. Structural fixes (inserting a binding for an upstream default, editing a list, deleting a directive) would need a Rust `Fixer` per kind, still restricted to constant templates (§6.3).

### 6.3 No secrets, no file reads

- **Constant replacements.** A replacement is a constant from the declaration. A template cannot refer to the file's text, the finding's message or evidence, or an evaluated value. For `sensitive` rules the evaluated value is a redacted projection anyway.
- **No reads.** The planner reads only the CST of the file the finding names, which the scan has already read. It opens no other file and never calls `SourceCtx::peek`.
- **Secret rules.** Secret rules (`sensitive: true`) get no fixes. Removing a secret from a file leaves it in Git history, and the real remediation (sops-nix, agenix, rotation) needs a human. Their registry tier stays `HasPlaceholders` or `Unspecified`.
- **Diff and notes.** `--diff` prints context lines from the user's file, which may contain secrets on neighbouring lines. Every line of the diff (old and new text) goes through `nixsast_rules::scrub_secrets`, the scrubber that also guards the source-literal fallback. Context lines are scrubbed from the whole text, so private-key blocks across lines are blanked too. A changed line is shown as written only when the rest of it passes the scrubber unchanged once the fixed option's key and literal (never secrets) are masked. Otherwise it is scrubbed: the scrubber would redact `PasswordAuthentication = true;` as a password assignment. The `would fix` and `fixed` notes show only the option path and the declared `from`/`to` constants.

## 7. Testing

| Layer | What | Where |
|---|---|---|
| Edit engine | Overlap detection and deferral, duplicate merge, bottom-up correctness, char boundaries, round trip, outside-span equality, new parse errors refused | `crates/nixsast-syntax/src/edit.rs` |
| Planner | Literal vs. computed, wrappers kept, paren and `''` strings, renamed alias paths, inline modules in `flake.nix`, wrong path or value, generated files, override chain, suppressed sibling, every table entry checked against the manifest | `crates/nixsast-policy/src/autofix.rs` |
| **Golden** (Layer 2) | For each rule with a fix: `rules/<ns>/<rule>/tests/fixed/<case>.nix` and `<case>.fixed.nix`. Every binding of the fix's paths in the input becomes a candidate. The output must match the `.fixed.nix` **byte for byte**, planning on the `.fixed.nix` must produce no edit (rescan to zero), and so must applying again (idempotence). Comments, layout and the bytes outside the edited literals must be unchanged. Every fix in the table needs at least one golden case | `crates/nixsast-policy/tests/autofix_golden.rs` |
| CLI writer and diff | The writer refuses a symlinked file, a symlinked directory, `..`, absolute and non-`.nix` paths, changed content and a planted temporary name (without following or removing it). A finding left at a fixed binding fails verification. Diff hunks, context, `\ No newline at end of file`, redaction and control-character escaping are checked | `crates/nixsast-cli/src/fix.rs` (unit tests) |
| CLI | Source-only with `--source-fallback` (no Nix): `--fix` applies only `MachineApplicable`; `--unsafe-fixes`; `--dry-run` and `--diff` write nothing (bytes and mtime unchanged); a suppressed binding is untouched; refusals for a symlinked file, a symlinked directory, a hard-linked file, a generated file, and an explicit file outside the root; the rescan leaves no fixable finding; flag conflicts | `crates/nixsast-cli/tests/fix.rs` |
| Sandboxed end to end | A synthetic flake (pinned nixpkgs, generated in a temporary directory) with weak settings: `--fix --unsafe-fixes` in `sandboxed-eval`. The report is the rescan's (a second sandboxed evaluation) and lists none of the fixed rules; a computed value (`lib.mkForce (!true)`) is reported, not fixed. This also covers `NXS-DAEM-004` and `NXS-DAEM-006`, which are not fallback rules | `crates/nixsast-cli/tests/fix_eval.rs` (`NIXSAST_NET_TESTS=1`) |

Layer 3 (evaluating every `.fixed.nix` as a host) is left for later: the golden files are not `tests/eval` cases.

## 8. First rules

All option paths and defaults were checked against the source at `nixos-26.11@a70507a5bf7d` (`a70507a5bf7d2cf17e49402ec3da4471a4d2867d`, store copy fetched with `nix flake metadata`) `[V]` [1].

| Rule | Option path(s) | Rewrite | Fix tier | Registry | Rationale |
|---|---|---|---|---|---|
| `NXS-DAEM-006` | `nix.settings.accept-flake-config` (freeform key; not declared by any NixOS module) | `true` → `false` | **MachineApplicable** | MachineApplicable | Nix's default. Flakes' `nixConfig` then needs confirmation or is ignored: slower (cache misses), never locked out |
| `NXS-DAEM-008` | `nix.settings.allow-unsafe-native-code-during-evaluation` (freeform key) | `true` → `false` | **MachineApplicable** | MachineApplicable | Nix's default. A configuration that uses `builtins.exec` fails loudly at its next evaluation, before activation. Evaluation runs in the client, so `--option allow-unsafe-native-code-during-evaluation true` undoes it without a daemon change `[I]`. Open question 2 |
| `NXS-DAEM-004` | `nix.settings.require-sigs` (`types.bool`, default `true`) | `false` → `true` | **MaybeIncorrect** | MachineApplicable | Default value, but a host updated by pushing unsigned closures as a non-trusted user (`nixos-rebuild --target-host … --sudo`) or substituting from an unsigned private cache stops accepting the **next** deployment. That is a remote lockout from deployments `[I]`. Open question 1 |
| `NXS-SSH-004` | `services.openssh.settings.PermitEmptyPasswords` (freeform `settings` key; booleans render as `yes`/`no`) | `true` → `false`, `"yes"` → `"no"` | **MaybeIncorrect** | MachineApplicable | Takes SSH access away from accounts that log in with an empty password. That needs `UsePAM = false` or `security.pam.services.sshd.allowNullPassword = true` (default `false`), so it is rare, but it is a lockout. Open question 1 |
| `NXS-SSH-001` | `services.openssh.settings.PermitRootLogin` (enum, default `"prohibit-password"`); alias `services.openssh.permitRootLogin` (`mkRenamedOptionModule`) | `"yes"` → `"prohibit-password"` | MaybeIncorrect | MaybeIncorrect | Root password logins stop. `"prohibit-password"` is the NixOS default and the smallest change that clears the rule (key logins keep working). The remediation text recommends `"no"` (open question 7) |
| `NXS-SSH-002` | `services.openssh.settings.PasswordAuthentication` (`nullOr bool`, default `true`); alias `services.openssh.passwordAuthentication` | `true` → `false`, `null` → `false` | MaybeIncorrect | MaybeIncorrect | Users without an SSH key are locked out |
| `NXS-DAEM-003` | `nix.settings.sandbox` (`either bool (enum ["relaxed"])`, default `true`) | `false` → `true` | MaybeIncorrect | MaybeIncorrect | Builds that need the network or host paths fail. On nix-darwin (default `false`) many packages do not build sandboxed. A shared builder also fails other users' builds |
| `NXS-AUTH-001` | `security.sudo.wheelNeedsPassword` (`types.bool`, default `true`) | `false` → `true` | MaybeIncorrect | MaybeIncorrect | `wheel` users without a password (key-only accounts, `hashedPassword = "!"`) and sudo-based deployment tools lose sudo |
| `NXS-NET-001` | `networking.firewall.enable` (`types.bool`, default `true`) | `false` → `true` | MaybeIncorrect | MaybeIncorrect | Every listening port not in `allowedTCPPorts`/`allowedUDPPorts` becomes unreachable. SSH stays open only through `services.openssh.openFirewall` (default `true`) |
| `NXS-BOOT-001` | `boot.loader.systemd-boot.editor` (`types.bool`, default `true`) | `true` → `false` | MaybeIncorrect | MaybeIncorrect | Removes boot-time recovery (`init=/bin/sh` at the console). The usual finding is the upstream default (`nixpkgs_default`), which has no binding to edit. Only an explicit `editor = true` is fixed |

Two fixes are honestly `MachineApplicable`, so `--fix` without `--unsafe-fixes` does little today. That is intended. Rated by the criterion in §1, most security flips can lock someone out or break a working configuration at runtime.

Not chosen, and why:

- `NXS-NET-002` (`openFirewall = false`): cuts remote SSH.
- `NXS-SSH-003` and `NXS-SSH-005` (PAM and MFA flows): could be added as `MaybeIncorrect` later.
- `NXS-SUP-007` (`http://` → `https://` in a flake input): the lock file records the old URL, so the flake no longer matches its lock, and the server may not offer HTTPS.
- List options such as `NXS-DAEM-001` `trusted-users`: need list edits.
- Every `HasPlaceholders` rule.

## 9. Not in this phase

- **Insertion fixes for upstream defaults.** For example `boot.loader.systemd-boot.editor = false;` at the `user_anchor`. This needs a formatter-aware insertion point and is `MaybeIncorrect` at best (open question 8).
- **Other edit kinds.** List edits, `nix.extraOptions` text edits, `NXS-META-001` directive removal, renamed-option migration.
- **Output formats.** JSON `remediation.edits` and SARIF `fixes[]` (open question 6).
- **LSP.** Code actions (§5.6).
- **Home Manager and nix-darwin-only rules.** The planner supports them unchanged (paths are matched on the binding as written). No fix is declared yet.

## 10. Implementation (2026-12-29)

| Part | Where |
|---|---|
| Edit engine | `crates/nixsast-syntax/src/edit.rs` (`TextEdit`, `select_non_overlapping`, `apply`, `verify`) |
| Planner and fix table | `crates/nixsast-policy/src/autofix.rs`, `crates/nixsast-policy/src/autofix/table.rs` |
| CLI flags, passes, writer | `crates/nixsast-cli/src/fix.rs`, `crates/nixsast-cli/src/main.rs` (`scan` split into `scan_core` and `finish`) |
| Golden files | `rules/<ns>/<rule>/tests/fixed/`: 17 cases for the ten rules in §8. 15 change the file; 2 must not (a computed value, `sandbox = "relaxed"`) |

Deviations from the sections above, as built:

- **Option and aliases.** A fix declaration names its canonical option (`option`) and its renamed aliases separately. A candidate's finding must report the canonical option.
- **Key range.** `PlannedFix` also records the binding's key range, which `--diff` masks (§6.3).
- **Refused writes.** A file the writer refuses (symlink, hard link, changed content) is left out of the later passes of the same run, so a refusal cannot loop until the cap.
- **Remediation variants (D2, merged 2026-12-30).** A finding carries the remediation variant chosen for its surface or branch, so its tier is the more conservative of the effective tier (§1) and that variant's `applicability`. A binding shared by several targets takes the strictest tier among them. If one target's variant is `HasPlaceholders` or `Unspecified`, the shared binding is not fixed for any target, as with a suppressed sibling. None of the ten rules' variants sets its own tier today.

Test evidence (2026-12-29, debug build, NixOS 26.11 host with Nix 2.34.9):

- `cargo test --workspace` passes all 48 test binaries. They include:
  - 5 edit-engine tests and 12 planner tests;
  - the 2 golden tests over 17 cases;
  - 6 CLI unit tests and 7 CLI tests.
- `cargo clippy --workspace --all-targets -D warnings` is clean.
- `NIXSAST_NET_TESTS=1 NIXSAST_REQUIRE_SANDBOX=1 cargo test -p nixsast-cli --test fix_eval` fixed 3 findings in 1 pass with 2 sandboxed evaluations. It took 174 s, including two nixpkgs pre-fetches.
- A deliberately wrong `.fixed.nix` makes the golden test fail.

## 11. Open questions for the maintainer

1. **Registry tiers of `NXS-SSH-004` and `NXS-DAEM-004`.** Should they go from `MachineApplicable` to `MaybeIncorrect` in `mvp-rules.yaml` and their metadata? The fix table already rates them `MaybeIncorrect`, and the effective tier is the minimum (§1). Until then, `nixsast explain` and the `pretty` tag still say "machine-applicable" for their remediation.
2. **`NXS-DAEM-008` as `MachineApplicable`.** A configuration that uses `builtins.exec` breaks at its next evaluation, loudly and before activation, and the user can undo it with `--option`. Keep it, or rate it `MaybeIncorrect`?
3. **Subcommand.** Should `nixsast fix` exist as an alias of `nixsast scan --fix` ([architecture.md](../architecture.md) §4.8), or only the flags (§9.1)?
4. **Schema.** May the `remediation.fix` metadata block (§6.2) land after the D2/D4 schema work, as its own commit?
5. **Low-confidence fallback findings.** Should `--source-fallback` findings (ADR-0009, confidence `low`) be fixable? They are now: their literal is in the file, whatever the effective value.
6. **Fixes in reports.** Should every scan fill JSON `remediation.edits` and SARIF `fixes[]`? GitHub code scanning would show them, but every golden report changes.
7. **Replacement value for `NXS-SSH-001`.** The fix writes `"prohibit-password"` (the default, the smallest change that clears the rule). The remediation text and the rule's `expected_condition` say `"no"`.
8. **Next edit kinds.** Should insertion fixes for `nixpkgs_default` findings, and the migration of renamed options, be the next kinds?
9. **Rescan cost.** In evaluation mode each pass is a full pre-fetch and evaluation (minutes on real flakes). Is a cap of 4 passes right? Should the rescan evaluate only the targets whose files changed?
10. **Generated-file heuristic and dirty-tree check.** Is the header test (§4.1) enough? Should a dirty-tree check exist, given that it would have to run Git in the scanned repository?

## Sources

1. NixOS/nixpkgs at `a70507a5bf7d2cf17e49402ec3da4471a4d2867d`, read from the store copy fetched with `nix flake metadata github:NixOS/nixpkgs/a70507a5bf7d…` (accessed 2026-12-29) — primary:
   - `nixos/modules/services/networking/ssh/sshd.nix` (`mkRenamedOptionModule` for `passwordAuthentication` and `permitRootLogin`, l. 194–205; `freeformType = settingsFormat.type`, l. 491; `PasswordAuthentication`, l. 551–557; `PermitRootLogin`, l. 558–572; `true`/`false` render as `yes`/`no`, l. 20–36) — https://github.com/NixOS/nixpkgs/blob/a70507a5bf7d2cf17e49402ec3da4471a4d2867d/nixos/modules/services/networking/ssh/sshd.nix
   - `nixos/modules/config/nix.nix` (`settings` with `freeformType = semanticConfType`, l. 218–220; `sandbox`, l. 272–275; `require-sigs`, l. 329–331; no declaration of `accept-flake-config` or `allow-unsafe-native-code-during-evaluation` anywhere under `nixos/modules`) — https://github.com/NixOS/nixpkgs/blob/a70507a5bf7d2cf17e49402ec3da4471a4d2867d/nixos/modules/config/nix.nix
   - `nixos/modules/security/sudo.nix` (`wheelNeedsPassword`, l. 57–59) — https://github.com/NixOS/nixpkgs/blob/a70507a5bf7d2cf17e49402ec3da4471a4d2867d/nixos/modules/security/sudo.nix
   - `nixos/modules/services/networking/firewall.nix` (`networking.firewall.enable`, l. 72–75) — https://github.com/NixOS/nixpkgs/blob/a70507a5bf7d2cf17e49402ec3da4471a4d2867d/nixos/modules/services/networking/firewall.nix
   - `nixos/modules/system/boot/loader/systemd-boot/systemd-boot.nix` (`editor`, l. 208–211) — https://github.com/NixOS/nixpkgs/blob/a70507a5bf7d2cf17e49402ec3da4471a4d2867d/nixos/modules/system/boot/loader/systemd-boot/systemd-boot.nix
   - `nixos/modules/security/pam.nix` (`allowNullPassword`, default `false`, l. 551–552) — https://github.com/NixOS/nixpkgs/blob/a70507a5bf7d2cf17e49402ec3da4471a4d2867d/nixos/modules/security/pam.nix
2. NixSAST research, Phase 4 finding model, §4 "Four-level applicability" — [../../research/04-product/finding-model.md](../../research/04-product/finding-model.md), citing `rust-lang/rust` `compiler/rustc_lint_defs/src/lib.rs` (accessed 2026-12-26) — secondary (internal synthesis) `[R]`.
3. NixSAST research, Track 1.4 linter UX, §4 "Autofix safety levels" (`cargo fix` refuses dirty trees; `ruff --unsafe-fixes`, `--diff`) — [../../research/01-landscape/linter-ux.md](../../research/01-landscape/linter-ux.md) (accessed 2026-12-26) — secondary (internal synthesis) `[R]`.
