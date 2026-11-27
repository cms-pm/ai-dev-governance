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
- [ ] Fix in place; full Astaire suite green after the fix
- [ ] Astaire v0.6.4 tagged locally
- [ ] ADG re-pin, VERSION, governance.yaml, CHANGELOG and matrix
- [ ] Release evidence; tag v1.3.2 locally
- [ ] Consumer re-pin and scan verified
- [ ] Pushes confirmed by the human, then GitHub Releases

## SCN-13.2–13.6: the five minors (planned, not started)
- [ ] U-13-2 tier and board decision by the human, before SCN-13.2

## SCN-13.7: Phase sign-off
- [ ] Human sign-off row
