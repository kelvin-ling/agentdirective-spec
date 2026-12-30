# Specification Reconciliation — Local Draft (2026-12-29)

Status: **Local branch only — NOT pushed or published.**  
Base commit: `88d3a3d` (`agentdirective-spec` `main`).  
Branch: `spec/v0.2.0-aut001-and-evidence-reconciliation`.

## Version changes prepared

| Artifact | Base (`88d3a3d`) | Local branch | Reason |
| --- | --- | --- | --- |
| `packs/AUT-001.yaml` | `1.1.0` (`review`) | `1.3.0` (`review`) | Removed unconditional `unit: "USD"` and dollar `choices` from `AUT-001-Q1`; requires explicit 8 boundary dimensions, plus scenarios `AUT-001-V4` (exact limit) and `AUT-001-V5` (reused key with different amount). Status remains `review` (`not_independent`). |
| `schemas/control-status-v1.schema.json` | v1 (no `directive_digest`) | v1 (optional `directive_digest`) | Binds an agent status report to the directive content digest (`integrity.canonical_digest`). Proves which content is meant, not authorship or truth. |
| `schemas/evidence-summary-v1.schema.json` | v1 (no `sensitivity`) | v1 (optional `sensitivity` block) | Backward-compatible addition capturing original `87.12%` and post hoc `4.64%` lexical sensitivity alongside exact sample counts (`129`, `BM-014`/`BM-015`/`BM-016`, `276`, `8`). |
| `README.md` | `AUT-001` `1.1.0` | `AUT-001` `1.3.0` + sensitivity caveat | Mirrors updated pack version and lexical sensitivity disclosure. |

## Licensing (unchanged)
- JSON Schemas: **Apache License 2.0** (`LICENSE`).
- Control Packs, failure patterns, evidence registry, characteristic dictionaries, coverage records, platform vocabulary, benchmark data: **CC BY 4.0** (`LICENSE-DATA.md`).
- Bundled AgenticScale spec v1 Python evaluator (in the trial ZIP, not in this spec repo): **Apache License 2.0**.

## Release facts snapshot (local checkout, undeployed)
- Control Packs: 34 (`0` released, `34` in review)
- Published schema contracts: 22 (20 paired valid/invalid fixture gates)
- `AgentDirective` Round 11 verified clean-tree test totals (`round11/production-integration`): `869` tracked Python tests (`873` when 4 untracked local frontier tests are present), `495` edge tests (4-way limit parser parity: `12,031` cases, `760` accepted, `11,271` rejected, `0` disagreements).

## Benchmark caveats
- Behavioural benchmark uses a single small local model (`qwen2.5-coder:7b`), not a frontier coding agent.
- Both `87.12%` and `4.64%` are lexical scores on identical assisted outputs; neither is a semantic or human evaluation.
- Frozen v2 benchmark files are untouched and not included in this spec change set.
- Known broken source link (`INC_RETENTION_ENFORCEMENT_2024`) remains noted in `README.md`.

## Pending before any publish
1. Owner approval to push/merge to `agentdirective-spec` `main`.
2. Verify `agentdirective.org` deployment state matches the published spec version (never claim a local branch is deployed).
