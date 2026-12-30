# Specification Reconciliation — Draft Branch (2026-12-30)

Status: **Feature branch only — `main` held at `88d3a3d` pending live deployment parity.**  
Base commit: `88d3a3d` (`agentdirective-spec` `main`).  
Branch: `spec/v0.2.0-aut001-and-evidence-reconciliation`.

## Version changes prepared

| Artifact | Base (`88d3a3d`) | Feature branch | Reason |
| --- | --- | --- | --- |
| `packs/AUT-001.yaml` | `1.1.0` (`review`) | `1.4.0` (`review`) | Removes unconditional `unit: "USD"` and dollar choices from `AUT-001-Q1`; adds explicit 8 boundary dimensions, `temporary_override` (`override_limit`, strict UTC `expires_at`, `revert_to_limit == baseline`), and scenarios `AUT-001-V4`–`V6`. Status remains `review` (`not_independent`; `V4`–`V6` post-date the `2026-08-28` maintainer review). |
| `schemas/collectsea-crosswalk-v1.schema.json` + `coverage/collectsea-crosswalk.json` | — | `1.0.0` | Strict Draft 2020-12 contract (`additionalProperties: false`) linking 14 canonical failure mechanisms (`SEA-FM-001`–`014`) onto 28 of 34 pre-existing draft Control Packs plus 16 curated incidents with explicit `scope_fit` (`direct` / `partial` / `counterexample`) and `what_agentdirective_does_not_prevent`. |
| `evidence/sources.json` + 5 `failure-patterns/*.json` | prior | reconciled | Aligns Zillow (`Form 8-K`, Nov. 2, 2021; `ANALOGY_ZILLOW_AUTOMATED_LIMITS`), Knight Capital (`34-70694.pdf`), Capital One (`nr-occ-2020-101.html`), Citibank (`20cv6539 Citibank Opinion.pdf`), Replit (`verified_journalism`), FTC Blackbaud final order (May 20, 2024; `ftc.gov` returns HTTP 403 to automated curl), DOT OIG `FI2026038`, VA OIG `20-01099-249`, and `COLLECTSEA_FAILURE_KB`. |
| `schemas/control-status-v1.schema.json` | v1 (no `directive_digest`) | v1 (optional `directive_digest`) | Binds an agent status report to `integrity.canonical_digest` (content integrity, not asymmetric signer authenticity). |
| `schemas/evidence-summary-v1.schema.json` | v1 (no `sensitivity`) | v1 (optional `sensitivity` block) | Captures original `87.12%` and post hoc `4.64%` lexical sensitivity alongside sample counts (`129`, `BM-014`/`BM-015`/`BM-016`, `276`, `8`). |
| `README.md` | `AUT-001` `1.1.0` | `AUT-001` `1.4.0` + crosswalk + caveats | Mirrors updated pack version, CollectSEA crosswalk, Blackbaud final order note, and lexical sensitivity disclosure. |

## Licensing (unchanged)
- JSON Schemas: **Apache License 2.0** (`LICENSE`).
- Control Packs, failure patterns, evidence registry, characteristic dictionaries, coverage records, platform vocabulary, benchmark data: **CC BY 4.0** (`LICENSE-DATA.md`).
- Bundled evaluator (in the trial ZIP, not in this spec repo): **Apache License 2.0**.

## Release facts snapshot (matching implementation branch)
- Control Packs: 34 (`0` released, `34` in review)
- Published schema contracts: `23` (`21` paired valid/invalid fixture gates)
- `AgentDirective` clean-tree verification: `874` tracked Python tests, `495` edge-runtime tests, `12,031` 4-way limit parser parity cases (`760` accepted, `11,271` rejected, `0` disagreements).

## Benchmark caveats
- Behavioural benchmark uses a single small local model (`qwen2.5-coder:7b`), not a frontier coding agent.
- Both `87.12%` and `4.64%` are lexical scores on identical assisted outputs; neither is a semantic or human evaluation.
- Frozen v2 benchmark files are untouched and not included in this spec change set.

## Pending before merging to `main`
1. Verify `agentdirective.org` live deployment matches the published spec version (never claim a feature branch is deployed).
2. Owner approval to merge `spec/v0.2.0-aut001-and-evidence-reconciliation` into `main`.
