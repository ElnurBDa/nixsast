---
title: Colmena hive nodes as evaluation targets
status: proposed
date: 2026-12-29
nixpkgs_ref: nixos-26.11@a70507a5bf7d
colmena_refs: v0.4.0@5fdd743a11, main@726d62dec974
---

# Colmena hive nodes as evaluation targets

> **Status: proposal (design first, maintainer-approved work item 2026-12-29).** The parts outside `eval_pass*` are implemented behind their own interface (`nixsast_eval::hive`, the hive evaluator `crates/nixsast-eval/nix/hive.nix`, the `colmena-flake-hive` repro). Listing and scheduling the new targets in `eval_pass` waits for WP-2 to merge. Nothing here changes a rule, a rule ID or the finding schema.

## TL;DR

- **Why.** Public dogfooding round 3: one of 54 repositories (`dolphin-emu/sadm`) exposes only a colmena hive, so nothing was evaluated. The other 8 of the 9 flake hives with a colmena input in rounds 1–4 also have `nixosConfigurations`, but a hive can add modules that only it applies (`misumisumi`: per-role `colmena.nix` files). Non-flake hives (`hive.nix`, 6 seen) need their pins (see [non-flake-targets.md](non-flake-targets.md)).
- **Target kind `colmena`, three sources, in this order of preference:**

  | Source | When | Evaluated with | Target name |
  |---|---|---|---|
  | Prepared flake hive | flake output `colmenaHive` with `__schema` and `nodes` | the repository's own colmena (its pinned `colmena.lib.makeHive`) | `colmenaHive.nodes.<node>` |
  | Raw flake hive | flake output `colmena` and no `colmenaHive` | NixSAST's hive evaluator, hermetic (`meta.nixpkgs` required) | `colmena.<node>` |
  | Non-flake hive | `hive.nix` at the root, pins per [non-flake-targets.md](non-flake-targets.md) | NixSAST's hive evaluator, non-hermetic (`<nixpkgs>` bound to the pinned nixpkgs) | `hive.nix#<node>` |

- **A node is a NixOS target.** `nodes.<node>` is an `eval-config.nix` result in every colmena version seen, so the NixOS extractor, the NixOS rules, Home Manager users and profiles apply unchanged.
- **No double counting.** A flake node whose name is also a `nixosConfigurations` name is evaluated there and not again (one note). Maintainer decision 2026-12-30: skip, as implemented.
- **`deployment.*` is declared, never extracted.** Nodes must type-check, so the options exist; no rule reads them in this slice. One proposed rule (`COLMENA-PROP-001`, below) would read `deployment.keys.*.text`, redacted.
- **S3-8:** one target per node, after NixOS, standalone Home Manager and darwin targets; listing is one evaluation run.

## Colmena versions in the dogfood repositories (source analysis only)

`[V]` read in a shallow clone of `zhaofengli/colmena` (MIT) at `v0.4.0` and `main@726d62dec974` (2026-12-18), outside this repository; `[V]` lock files and `flake.nix` of the dogfood clones (`~/.cache/nixsast-public-dogfood/`, read only, nothing evaluated on the host).

| Colmena ref in `flake.lock` | Repositories | Flake output read by that colmena's CLI |
|---|---|---|
| `v0.4.0` (`5fdd743a11`, 2023) | misumisumi | `colmenaHive` if present (schema `v0`), else `outputs.colmena` evaluated by the CLI's own `eval.nix` (`src/nix/hive/flake.nix` `processFlake`) |
| `main` 2025-11 (`349b035a50`) | JulienMalka | `colmenaHive` |
| `v0.5.0` (`948491ae03`) | NixOS/infra | `colmenaHive` (schema `v0.5`) |
| `main` 2026 (`d135c22028`, `75afae47e7`, `726d62dec9`) | chaos-jetzt, dolphin-emu, GaetanLepage, NickCao, otavio, sumnerevans | `colmenaHive` only: "The flake must expose a top-level `colmenaHive` output" (`src/nix/hive/mod.rs`) |

- **Prepared hive.** `colmena.lib.makeHive rawHive` = `import ./src/nix/hive/eval.nix { inherit rawHive; hermetic = true; … }` in both versions. The result has `__schema` (`"v0"` in 0.4, `"v0.5"` on main) and `nodes`, `toplevel`, `deploymentConfig`, `evalSelected`, `introspect`, `metaConfig`.
- **`nodes.<name>`** is `evalConfig { system; modules = [ nixpkgsModule assertionModule keyChownModule keyServiceModule deploymentOptions hive.defaults ] ++ configs; specialArgs = { name; nodes = uncheckedNodes; } // meta.specialArgs // meta.nodeSpecialArgs.<name>; }`, where `evalConfig = import (npkgs.path + "/nixos/lib/eval-config.nix")` and `npkgs` is `meta.nodeNixpkgs.<name>` or `meta.nixpkgs` (0.4: `inherit (npkgs) system`; main: `inherit (npkgs.stdenv.hostPlatform) system; inherit (npkgs) lib`). `configs` is the node's value, or each element when it is a list. `uncheckedNodes` is the same with `_module.check = false` prepended.
- **Raw hive** (both versions): an attrset, or a function called with `{ }`; `meta` (or NixOps-style `network`, not both), `defaults`, and every other attribute is a node. `meta.nixpkgs` may be a path or a nixpkgs function only when not hermetic; in a flake (`hermetic = true`) it must be an initialized nixpkgs set, else colmena throws.
- **Non-flake** `hive.nix` (CLI `-f`, default `hive.nix`): `eval.nix { rawHive = import hive.nix; hermetic = false; }`, so `meta.nixpkgs` defaults to `<nixpkgs>`.

Patterns in the 9 flake hives with a colmena input in rounds 1–4 (source survey, `[V]`): 8 have `colmenaHive = colmena.lib.makeHive …`; JulienMalka has only a raw `colmena` output (and a `hive.nix` that returns it), as does delroth (round 4, no colmena input). 8 of the 9 also have `nixosConfigurations`; at least 3 build one from the other (NickCao: `nixosConfigurations = … // self.colmenaHive.nodes`; otavio: `mkColmenaFromNixOSConfigurations self.nixosConfigurations`; misumisumi: the hive maps `self.nixosConfigurations`), so their node names repeat. Non-flake `hive.nix` (6): Atemu and justinas (nixpkgs from channels or an unhashed `fetchGit`), Freifunk-Rhein-Neckar, erdfern, vringar (npins), jakehamilton (built from its own project tool).

## Listing and evaluation

All in the existing offline evaluation sandbox, with `SAFE_EVAL_FLAGS` and the pre-fetched flake inputs; the expressions are NixSAST's own and select names with escaped strings (security review L1), never by splicing them into the installable.

1. **Listing** (one run per source, like the per-output listings of EV-1):
   - prepared: `path:<flake>#colmenaHive` with `--apply 'h: if builtins.isAttrs h && h ? __schema && h ? nodes then builtins.attrNames h.nodes else null'`. Listing `nodes` forces only the hive's attribute names, not a node. `null` (not a prepared hive) is a listing error `not-a-hive` on target `colmenaHive`.
   - raw (only when there is no `colmenaHive`): `path:<flake>#colmena` with an apply that calls a function with `{ }` and drops `meta`, `network` and `defaults` (`nixsast_eval::hive::RAW_NODE_NAMES`).
   - non-flake: `hive.nix` through the non-flake evaluation of [non-flake-targets.md](non-flake-targets.md).
2. **Evaluation of one node:** the NixOS extractor applied to
   - prepared: `(getAttr "<node>" h.nodes)` of `colmenaHive`: the repository's colmena builds it exactly as `colmena apply` would;
   - raw / non-flake: `(getAttr "<node>" ((HIVE) { rawHive = h; hermetic = …; }).nodes)` with NixSAST's evaluator `crates/nixsast-eval/nix/hive.nix` (embedded like the extractor). It follows the semantics above: `meta`/`network`, `defaults`, list-valued nodes, `nodeNixpkgs`, `specialArgs`/`nodeSpecialArgs`, `name` and `nodes` special arguments with `_module.check = false` for `nodes`, the `nixpkgs.overlays`/`nixpkgs.config` merge from `meta.nixpkgs` (`mkBefore`), and colmena's rule that a hermetic hive needs an initialized `meta.nixpkgs`. It does **not** add colmena's `keyChownModule`/`keyServiceModule` (they generate `<key>-key.service` units at deploy time) or `assertionModule`; it declares `deployment.*` (below). It is NixSAST's own code, written from the behaviour described here, not a copy of colmena's file.
3. **Why not always NixSAST's evaluator?** For a prepared hive the repository pins its colmena, and that version (with its key modules and schema) is what is deployed; reusing it costs nothing extra (the input is already pre-fetched). The evaluator is the fallback where no colmena code is in the lock (raw flake hives, `hive.nix`).
4. **Dedupe.** Flake nodes whose name equals a `nixosConfigurations` attribute are not targets; one note says how many and that they were evaluated as `nixosConfigurations`. Non-flake hives have no `nixosConfigurations`. The hive may add modules the plain host lacks (misumisumi's per-role `colmena.nix`), but evaluating both doubles findings on the shared lines; the maintainer decided on 2026-12-30 to skip such nodes with the note, and the count is recorded so a later change can be measured.

## `deployment.*` options

- Colmena declares `deployment.targetHost` (default the node name), `targetPort`, `targetUser` (`"root"`), `allowLocalDeployment`, `buildOnTarget`, `tags`, `keys.<name>` (`text`, `keyFile`, `keyCommand`, `destDir`, `path`, `user`, `group`, `permissions`, `uploadAt`), `replaceUnknownProfiles`, `privilegeEscalationCommand`, `sshOptions` `[V]` (`src/nix/hive/options.nix`).
- Prepared hives get colmena's own declarations. NixSAST's evaluator declares the same names with the same defaults on a freeform submodule (`attrsOf anything`), so unknown or newer `deployment.*` settings still type-check and modules that read `config.deployment.tags` still evaluate.
- **Ignored for rules.** No rule reads `deployment.*`, so the extractor never touches it; the values (hosts, users, key paths) never leave the sandbox. `deployment.keys.*.keyFile` path literals stay covered by the source rule `NXS-SEC-003` (G24: only in a flake hive, where the repository is in the store anyway).
- `deployment.keys.<name>.text` is the one `deployment.*` value with security weight: see the proposed rule below.

## Rule `NXS-SEC-013` (proposed as `COLMENA-PROP-001`): a literal secret in `deployment.keys.<name>.text`

> **Approved by the maintainer on 2026-12-30** as `NXS-SEC-013`: default tier, severity `high`, eval rule on colmena targets, structural detection only (the extractor reports that a literal key text is set, never its value; `keyFile` / `keyCommand` are not findings), secret canaries for every format and all three test layers. To be implemented after the colmena integration; it enters [`mvp-rules.yaml`](../mvp-rules.yaml) with the implementation. The table below is the proposal it was approved from; where they differ, the approval wins (no `critical` level, no source leg required).

| Field | Proposal |
|---|---|
| What | `deployment.keys.<name>.text` set to a string literal written in the repository |
| Why | colmena uploads the key to the host at deploy time (`destDir`, default `/run/keys`) instead of putting it in the target's store, but `text` makes the secret part of the configuration: it is committed in plaintext and, in a flake hive, copied into the deployer's world-readable store with the flake source `[V]` (`src/nix/hive/options.nix`: `text`, `keyFile`, `keyCommand`, "One of `text`, `keyCommand` and `keyFile` must be set") |
| Does `.text` reach the store? (checked 2026-12-30, colmena `v0.4.0@5fdd743a11` and `main@726d62dec974`, the same in both) | **Target's store: no.** The `keys` option is documented as "Secrets are transferred to the node out-of-band and never ends up in the Nix store" (`src/nix/hive/options.nix`); colmena's own modules read only `uploadAt`, `path`, `user` and `group` ("We must be careful not to access `text` / `keyCommand` / `keyFile` here", `src/nix/hive/modules.nix`); the CLI reads the text from the evaluated deployment configuration and uploads it over SSH (`src/nix/key.rs` `KeySource::Text`, `Key::read`). **Deployer's store: yes for flake hives**, because "Nix will copy the entire flake (everything tracked by git) into the Nix store during evaluation" (manual, `features/keys.md`, "Flakes"); a non-flake `hive.nix` is read from the working tree and is not copied by evaluation, unless the configuration copies the file itself (`"${./hive.nix}"`) `[V]`. In every case the plaintext is in the repository's history. The rule description says this; the finding's wording does not claim a store copy on the target |
| Severity | `high`; `critical` when the text holds private-key material (`-----BEGIN … PRIVATE KEY-----`) |
| Not reported | an empty string; non-literal values (`builtins.readFile`, which `NXS-SEC-003` covers when it reads a repository file, or computed strings); text that is only public material: a PEM `CERTIFICATE` / `PUBLIC KEY` block or an `ssh-*` / `ecdsa-*` public key line |
| Source leg | a `deployment.keys.<name>.text` (or `.text` under a `deployment.keys."<name>"` attrset) binding whose value is a string literal, in any file; runs on hives that are never evaluated (most non-flake hives) |
| Eval leg | colmena node targets: `deployment.keys.*.text` as a `sensitive: true` option path, so the extractor emits only the structural projection (`isSet`, `isEmpty`, `hasInlineSecretKey`), never the value |
| Remediation | `keyCommand = [ "pass" "show" "<name>" ]` or `keyFile = "/path/outside/the/repository"` (a string, read at deploy time), or a secrets manager (agenix, sops-nix) |
| Prevalence | source grep of the dogfood clones (rounds 1–4): 21 files use `deployment.keys`; no literal `text` was found, `keyFile`/`keyCommand` dominate. Value is mainly preventive; low false-positive risk |
| Tests | the three layers as for other secret rules; the `colmena-flake-hive` repro's `deployment.keys."db-password".text` canary becomes its first positive case (and must stay redacted) |

## Provenance expectations

| Value from | Expected origin and location |
|---|---|
| A module file in the repository (`imports = [ ./machines/x ]`) | `user_config` with the line, as for `nixosConfigurations` (the flake source is the root copy) |
| A node or `defaults` written inline in `flake.nix` or `hive.nix` | anonymous modules (`<unknown-file>`): the G39/G40 inline-module search finds the line when one file binds the option; otherwise no line (open gap 8 of round 3) |
| Colmena's own modules (prepared hives) | `third_party_module`, input `colmena`, with `input_rev` |
| `meta.nixpkgs = import nixpkgs { config = …; }` → the evaluator's `nixpkgs.config` merge | definition file is the evaluator's marker module (`_file = "<nixsast colmena hive>"`), not a repository file: no line, origin `user_config` without location. Mapping it to the `import nixpkgs { config.… }` binding is follow-up work for the provenance crate (WP-2's area) |
| nixpkgs defaults | `nixpkgs_default` with the upstream declaration and an anchor, unchanged |

## Evaluation budget (S3-8) and limits

- One target per node, counted against `--max-eval-targets` after the NixOS, standalone Home Manager and darwin targets (so adding colmena never pushes an existing target past the cap). Nodes are sorted by name within a source; deduped nodes do not count.
- Each listing is one evaluation run under the per-run timeout and the `--eval-budget` clamp; a listing past the budget is an `eval-budget` entry on its source (`colmenaHive`, `colmena`, `hive.nix`).
- A node evaluation may force other nodes through the `nodes` argument (cross-node references). It stays one run with the usual per-run timeout, memory and store-write caps; no new limit.
- Pre-fetch is unchanged for flake hives (the colmena input is an ordinary locked input under the job-store cap).

## Failure codes

Existing codes apply per node (`timeout`, `restrict_eval`, `missing_attr`, `type_error`, `abort`, `empty-extraction`, `size-cap`, …; bisection as for NixOS hosts). New:

| Stage / code | Target | Meaning |
|---|---|---|
| `eval` / `not-a-hive` | `colmenaHive` or `colmena` | The output exists but is not a prepared hive (no `__schema`/`nodes`) or a raw hive (not an attrset or a function) |
| (note, no error) | – | `N colmena nodes are also nixosConfigurations and were evaluated there` |

Colmena's own errors (an uninitialized `meta.nixpkgs` in a hermetic hive, a node named `defaults`) are `throw`s and classified from the final error as today (`abort`/`other`); their text never reaches reports.

## Tests

- Unit (`nixsast_eval::hive`): node naming and quoting, the listing applies, dedupe against `nixosConfigurations`, ordering for S3-8.
- Sandboxed, `NIXSAST_NET_TESTS=1` (pins the fixture nixpkgs `a70507a5bf7d`): the synthetic flake hive [`repros/colmena-flake-hive`](../../../experiments/M1.9-public-dogfood/repros/colmena-flake-hive) has a prepared hive (a hand-built `{ __schema; nodes; }`, so no colmena input is fetched) and a raw hive; a node's `services.openssh.settings.PermitRootLogin`, a `defaults` value, a `deployment.*` setting that must type-check, and a `nodes.<other>` reference are checked through the extractor.
- Real colmena: the coverage re-measure scans `dolphin-emu/sadm` (colmena `75afae47e7`) once integrated.

## Integration after WP-2

`eval_pass`: list `colmenaHive` / `colmena` after `darwinConfigurations`; schedule nodes as NixOS targets (`HostCtx` with the node's selector instead of `nixosConfigurations.<host>`); extend `extract::is_empty_extraction` to the colmena sets (done in `nixsast_eval::extract::is_nixos_set`); main.rs: split sub-targets (`<target>/home-manager.users.<user>`) at the last `/home-manager.users.` so `hive.nix#web/…` and file targets keep working.
