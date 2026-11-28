# v1.3.2 Release Evidence Bundle

Generated on: 2026-11-27
Release type: patch. Astaire binary-file tolerance (Phase 13, SCN-13.1).

## Published Surfaces

- Governance release tag: `v1.3.2`. It is cut on `main` after the PR merges, and the human confirms every push.
- Consumer bootstrap branch: `consumer/bootstrap-v1.1.0` (unchanged).
- Astaire: `v0.6.4` (`4e0a93e`), up from `v0.6.3` (`e6a7737`).

## Validation Summary

- **Astaire.** Five regression tests (scan, board scan, card rescan, sync, context) were each **red before** the fix, measured with `src/` stashed, and green after. The full Astaire suite passed: 485 tests.
- **Validators.** `scripts/validate_governance.sh` passed, and so did `scripts/validate_astaire_wiring.sh --root .`.
- **Lint.** `.astaire/astaire lint` reported 0 errors. That is the health report in this directory, produced by the bundled Astaire v0.6.4.
- **Secrets.** `gitleaks` found no leaks in the Astaire release commit.
- **Consumer validation.** It ran in a throwaway consumer worktree pinned to the release candidate, never on the consumer's real pin (SCN-13.1-05). The results are recorded in the Phase 13 TO-DO.

## Checklist

- **Scope.** No doctrine, contract, manifest-schema or validator change. There is no migration and no exception.
- **Production code.** The change is in Astaire only, about 50 lines. It adds no new state and no new API. The complexity note is in `docs/planning/chunks/phase-13-chunks.md` §SCN-13.1.
- **Version-bearing files.** `VERSION` reads `1.3.2`. `governance.yaml`, the example manifest and the three validation fixtures read `v1.3.2`.
