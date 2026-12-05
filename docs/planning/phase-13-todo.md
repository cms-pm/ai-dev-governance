---
phase: 13
stage_produced: plan
---

# Phase 13: Running TO-DO

Linked to: `docs/planning/chunks/phase-13-chunks.md`,
`docs/planning/pool_questions/phase-13-consumer-fold-back.md`,
`docs/planning/phase-13-risks.md`.

## SCN-13.0: Bootstrap
- [x] Pool, chunk plan, risks and TO-DO authored
- [x] Traceability rows and pending sign-off row
- [x] Astaire scan and lint (0 errors after `lint --fix` regenerated a stale L0)
- [x] Score #1: default PASS, strict FAIL (P13-F1..F20 addressed)
- [x] Score #2: (A) 0.0314 / 4.25, strict FAIL on confidence (G1..G11 addressed)
- [x] Score #3: (A) 0.0131 / 4.50, **strict PASS**; (B) default PASS, directional (H1..H6 addressed)

## SCN-13.1: Astaire v0.6.4 and ADG v1.3.2
- [x] All five regression tests fail before the fix (measured with `src/` stashed)
- [x] Fix in place; full Astaire suite green after the fix (485 passed)
- [x] Astaire v0.6.4 committed (`4e0a93e`) and tagged locally; gitleaks clean
- [x] ADG re-pin, VERSION, governance.yaml, example manifest, three fixtures, CHANGELOG and matrix
- [x] Release evidence (validate_governance and wiring pass; lint 0 errors). Release-candidate commit on `SCN-13.1`; **the tag is cut on `main` after the PR merges** (ADG squash-merges release PRs)
- [x] Consumer verified in place against the candidate, with the committed pin unchanged and restored afterwards:
  - `validate_bootstrap.sh` exit 0, 34 PASS, with governanceVersion previewed at v1.3.2;
  - suite: 1068 passed;
  - `astaire scan` completes, skipping only the bench photo;
  - lint: 0 errors.
- [ ] Consumer real re-pin to the released `v1.3.2` tag (after release)
- [ ] Pushes confirmed by the human, then GitHub Releases

## SCN-13.2–13.6: the five minors (planned, not started)
- [ ] U-13-2 tier and board decision by the human, before SCN-13.2

## SCN-13.7: Phase sign-off
- [x] Interim sign-off (SCN-13.0 and 13.1 only), by the human on 2026-12-03
- [ ] Human sign-off row
