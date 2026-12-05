---
phase: 13
stage_produced: plan
---

# Phase 13 Risk Log: Consumer Fold-Back

Linked to: `docs/planning/pool_questions/phase-13-consumer-fold-back.md`,
`docs/planning/chunks/phase-13-chunks.md`.

## Open Risks

| ID | Title | Severity | Likelihood | Trigger SCN(s) | Mitigation | Owner | Review Window |
|---|---|---|---|---|---|---|---|
| R-13-01 | **Instance leakage.** Consumer specifics leak into public core text: chip names, instrument products, bench numbers, device identifiers. | High | Medium | SCN-13.2–13.6 | Banned-names lint on every brief before authoring (pool Q6). Evidence is cited, never copied. A checker reviews each diff for instance terms. | Accountable Delivery Lead | each minor |
| R-13-02 | **Over-generalisation.** A practice proven in one embedded consumer is stated as universal, but carries embedded assumptions. | Medium | Medium | SCN-13.2–13.6 | Each brief states the conditions under which the rule applies. Normative force (MUST vs SHOULD) is kept to what the evidence supports. | Accountable Delivery Lead | each minor |
| R-13-03 | **A hidden breaking change.** An "additive" rule silently tightens an existing gate for current consumers. | Medium | Low | SCN-13.2–13.6 | The checker checks for breaking change. The stop rule (pool Q4) applies. The consumer validates each candidate in a throwaway worktree, never on its real pin. | Accountable Delivery Lead | each minor |
| R-13-04 | **The tier gate cannot be staffed.** High tier requires "chair signoff + reviewer" and a board. ADG has one human maintainer. | Medium | High | SCN-13.2–13.6 | U-13-2 is decided by the human before SCN-13.2's chunk plan is scored. Precedent: in Phases 8.2–10, a board was chaired by a simulated persona (BM-012), with cms-pm as the named human approver. Human chair approval of the board composition is still required. | Accountable Delivery Lead | before SCN-13.2 |
| R-13-05 | **The binary skip hides a real artifact.** A legitimate text artifact in a non-UTF-8 encoding is silently dropped from the scan. | Low | Low | SCN-13.1 | Every skipped file is logged at INFO. The fix is documented in the CHANGELOG. Planning artifacts are UTF-8 by convention. | Accountable Delivery Lead | SCN-13.1 |

## Carry-Forward

| ID | Disposition in Phase 13 |
|---|---|
| R-8.2-02, R-8.2-05 | Monitor, unchanged. They wait on downstream adoption; this phase adds a consumer but changes no adoption path. |
| R-9-04, R-9-05 | Monitor, unchanged. No mutation-threshold or test-design doctrine is touched. |
| R-10-02, R-10-03, R-10-04 | Monitor, unchanged. No CodeGraph doctrine is touched. The consumer's CodeGraph index being unavailable (2026-11-27) is a consumer matter. |
| R-11-04, R-11-06, R-11-07, R-11-10, R-11-11 | Inherited unchanged from Phase 12 (Phase 11 is still deferred). |
| R-12-04 | Monitor. Name churn continues to apply. |
