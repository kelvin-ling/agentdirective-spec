# AgentDirective specification

Versioned safeguards for software built with AI coding agents: what to decide,
what to build and what to test before an agent writes the code.

- Use it: https://agentdirective.org (no account) or connect a coding agent to
  the MCP endpoint `https://agentdirective.org/mcp` (see `server.json`).
- Documentation: https://docs.agentdirective.org
- Methodology version: 0.1.0

## What is here

| Folder | Contents |
| --- | --- |
| `packs/` | 34 Control Packs (JSON despite the `.yaml` extension), validated by `schemas/control-pack-v1.schema.json` |
| `failure-patterns/` | Grounding records separating disclosed fact, supported interpretation and analogy |
| `evidence/` | Evidence source registry |
| `characteristics/` | Characteristic taxonomy and the deterministic signal dictionary |
| `coverage/` | Covered and open control areas, a partial MITRE ATT&CK crosswalk, and the 14-mechanism / 16-incident CollectSEA failure crosswalk (`collectsea-crosswalk.json`) |
| `benchmarks/` | Benchmark scenarios and published results, including the sealed holdout |
| `schemas/` | JSON Schemas for packs, directives, status files and reports |

## Status, honestly

0 of 34 packs are released. The rest are `review`: checked by
maintainers at most, not independently reviewed. A pack moves to `released` only
with an independent technical and evidence review recorded in its `review` block.
Packs are design guidance, not certification, compliance or proof of safety.

| Pack | Title | Version | Status |
| --- | --- | --- | --- |
| `AI-001` | Untrusted Content and Tool Separation | 1.1.0 | review |
| `AI-002` | Model Output Validation | 1.0.0 | review |
| `AI-003` | High-Consequence Model Review | 1.0.0 | review |
| `AI-004` | Grounded Model Output and Instruction Separation | 1.0.0 | review |
| `AUT-001` | Bounded Autonomous Action | 1.4.0 | review |
| `AUT-002` | Bounded Irreversible and Bulk Action | 1.1.0 | review |
| `AUT-003` | Cost and Quota Boundary | 1.0.0 | review |
| `AUT-004` | Automated Work Completeness and Accuracy | 1.0.0 | review |
| `AUT-005` | Work That Should Have Happened | 1.0.0 | review |
| `CHG-001` | Protected Production Change | 1.0.0 | review |
| `CHG-002` | Deployment Rollback and Recovery | 1.0.0 | review |
| `CHG-003` | Runtime Configuration and Feature Switches | 1.0.0 | review |
| `DAT-001` | Sensitive Data Boundary | 1.1.0 | review |
| `DAT-002` | Controlled Data Export | 1.0.0 | review |
| `DAT-003` | Tenant Data Isolation | 1.0.0 | review |
| `DAT-004` | Retention and Deletion Boundary | 1.0.0 | review |
| `DAT-005` | Record Accuracy and Correction | 1.0.0 | review |
| `DAT-006` | Protected Transit Between Components | 1.0.0 | review |
| `DAT-007` | Stored Data and Key Boundary | 1.0.0 | review |
| `IDN-001` | Least Authority for Automated Tools | 1.0.0 | review |
| `IDN-002` | Temporary Privilege Expiry | 1.0.0 | review |
| `IDN-003` | Tenant-Scoped Authority | 1.0.0 | review |
| `IDN-004` | Access Rights and Authorization Boundary | 1.0.0 | review |
| `IDN-005` | Account Identity and Session Boundary | 1.0.0 | review |
| `INP-001` | Untrusted Input Handling | 1.0.0 | review |
| `INP-002` | Uploaded File and Document Handling | 1.0.0 | review |
| `OBS-001` | Traceable Consequential Actions | 1.1.0 | review |
| `OBS-002` | Administrative Change Visibility | 1.0.0 | review |
| `OBS-003` | Failure Visibility and Escalation | 1.0.0 | review |
| `OBS-004` | Records That Survive and Can Be Relied On | 1.0.0 | review |
| `REL-001` | External Dependency Partial Failure | 1.1.0 | review |
| `REL-002` | Irreversible Dependency Reconciliation | 1.0.0 | review |
| `REL-003` | Dependency Rate and Load Protection | 1.0.0 | review |
| `REL-004` | Data Durability and Tested Restore | 1.0.0 | review |

## Reading the behavioural results

`benchmarks/behavioural-results.json` comes from one small local model
(`qwen2.5-coder:7b`), not a frontier coding agent. The completed assisted run used
hand-off wording 1.0.0, listed under `superseded_handoffs`: the model raised 97%
of the open decisions but answered 87% of them itself instead of leaving them to
the user. The wording was rewritten as 2.0.0 because of that result. A full run
of 2.0.0 is not finished, so the file has no assisted result for it.

**Lexical sensitivity disclosure (2026-12-29):** On identical assisted outputs
from the 276 original generations (129 scorable answers per arm; 3 zero-topic
scenarios: `BM-014`, `BM-015`, `BM-016`) plus 8 additional paired responses,
the frozen lexical rule scores **87.12%** usurped; a post hoc sensitivity
removing the optional `decision:` label cue regex shifts the score to **4.64%**
usurped. Both are lexical scores on identical outputs, not human evaluations.
Any future scoring version must predeclare a semantic audit and an independent
labeler before viewing new outcomes.

## Known issues

- `INC_RETENTION_ENFORCEMENT_2024` (FTC Blackbaud) was updated from the Feb. 2024 proposed-order URL (404 on 2026-12-22; archived at https://web.archive.org/web/20261119031321/https://www.ftc.gov/news-events/news/press-releases/2024/02/ftc-order-will-require-blackbaud-delete-unnecessary-data-boost-safeguards-settle-charges-its-lax) to the May 20, 2024 final order URL (`https://www.ftc.gov/news-events/news/press-releases/2024/05/ftc-finalizes-order-blackbaud-related-allegations-firms-security-failures-led-data-breach`). Automated `curl` requests to `ftc.gov` receive HTTP `403` from bot filtering.

## Corrections and reviews

Open an issue to report an error in a pack, a broken source, or to volunteer as
an independent reviewer. Accepted corrections are recorded with a new pack
version and in the public changelog at https://agentdirective.org/changelog.

## Licence

Data, packs and documentation: CC BY 4.0 (`LICENSE-DATA.md`). Schemas: Apache
2.0 (`LICENSE`). Cite with `CITATION.cff`.
