---
title: <Report title>
phase: <N>
track: <N.M>
answers: [RQx, RQy]        # research questions from docs/research/PLAN.md §2
tests: [Hx]                # hypotheses from PLAN.md §3, if any
status: draft              # draft → fact-checked → final
date: YYYY-MM-DD
nixpkgs_ref: <branch@short-commit, e.g. nixos-26.11@abc1234 — or n/a>
---

# <Report title>

## TL;DR

<!-- 3–6 bullets. State the answers, not the process. -->

-

## Scope & method

<!-- What you examined, how, what you deliberately excluded, timebox used. -->

## Findings

<!-- Tag every claim: [V] verified against a primary source (official docs, source code, spec);
     [R] reported by a secondary source (blog, forum, earlier scan), not independently confirmed;
     [I] our inference. Cite [V]/[R] claims with a source number. Prefer tables for comparisons. -->

### <Finding 1>

<Claim.> [V] [1]

## Hypothesis verdicts

<!-- Only if this track tests hypotheses. -->

| Hypothesis | Verdict (supported / rejected / inconclusive) | Evidence |
|---|---|---|

## Implications for NixSAST

<!-- Concrete: adopt / avoid / investigate further. Link candidate weakness IDs or ADRs. -->

-

## Open questions

-

## Sources

<!-- Numbered. Mark primary vs secondary. -->

1. <Title> — <URL> (accessed YYYY-MM-DD) — primary
