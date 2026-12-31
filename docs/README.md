# NixSAST documentation

Documentation flows in one direction: **research** (evidence, with sources) feeds **design** (what we build), and **decisions** (ADRs) record why we chose it.

```
docs/
├── README.md                  ← you are here
├── glossary.md                Terms used across the docs
├── research/
│   ├── PLAN.md                ★ Multi-phase research plan: objectives, RQs, hypotheses, tracks, outputs
│   ├── 00-bootstrap/          Phase 0: initial landscape scan (unverified leads)
│   ├── 01-landscape/          Phase 1: existing tools, prior-art scanners, usage & demand
│   ├── 02-taxonomy/           Phase 2: threat model, weakness catalog, compliance mapping
│   ├── 03-feasibility/        Phase 3: parsing, evaluation, provenance, safe eval, rule engine, stack
│   ├── 04-product/            Phase 4: finding model, output formats, integrations, OSS strategy
│   ├── 05-corpus/             Phase 5: real-world corpus, prevalence, accuracy methodology
│   └── 06-synthesis/          Phase 6: research summary, risks, red-team review
├── design/                    Architecture, specs, MVP rule catalog (filled in Phase 6)
├── decisions/                 ADRs: numbered, immutable once accepted
└── templates/                 research-report.md, tool-profile.md, weakness-entry.yaml, adr.md
```

Each phase directory has a `README.md` that indexes its deliverables and their status, and a `SUMMARY.md` written when the phase closes.

## Conventions

- **File names:** `kebab-case.md`. Phase directories are numbered `NN-name/`.
- **Front matter:** every research report has YAML front matter (see the templates). `status` moves `draft → fact-checked → final`.
- **IDs:** `RQn` research questions, `Hn` hypotheses (both defined in PLAN.md); `NXW-NNN` catalogued weaknesses; `ADR-NNNN` decisions.
- **Evidence:** confidence tags `[V]` / `[R]` / `[I]` with numbered sources. See [AGENTS.md](../AGENTS.md) for the full evidence and safety rules.
- **Links:** relative paths only.
