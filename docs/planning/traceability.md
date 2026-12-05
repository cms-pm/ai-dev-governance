# Acceptance Traceability — Phase 1 integration

Each acceptance ID maps to an implementation path, an evidence artifact, and a
status. Evidence paths resolve under `docs/releases/` or `docs/validation/`
per `governance.yaml` (SCN-1.1).

| ID | Chunk | Implementation Paths | Evidence Link | Status |
|----|-------|----------------------|---------------|--------|
| SCN-1.1-01 | SCN-1.1 | `governance.yaml`, `docs/governance/exceptions.yaml` | `docs/validation/scn-1.1/validate_governance.log` | pending |
| SCN-1.2-01 | SCN-1.2 | `runbooks/SUBMODULE_PINNING.md`, `runbooks/COMPATIBILITY_MATRIX.md` | `docs/validation/scn-1.2/matrix-diff.md` | pending |
| SCN-1.3-01 | SCN-1.3 | `.gitmodules`, `runbooks/COMPATIBILITY_MATRIX.md` | `docs/validation/scn-1.3/pin-evidence.md` | pending |
| SCN-1.4-01 | SCN-1.4 | `.rtk/`, `scripts/rtk-local.sh`, `docs/releases/rtk/` | `docs/releases/rtk/v0.6.0-bundle.md` | released |
| SCN-1.5-01 | SCN-1.5 | `contracts/governance-manifest.schema.json`, `adapters/tooling/GRAPHIFY_CONTEXT_ADAPTER.md` | `docs/validation/scn-1.5/schema-validate.log` | pending |
| SCN-1.6-01 | SCN-1.6 | `core/SECURITY_CONTROLS.md`, `adapters/tooling/GRAPHIFY_CONTEXT_ADAPTER.md`, `scripts/run_graphify.sh`, `core/EVIDENCE_CONTRACT.md` | `docs/validation/scn-1.6/mode-switch-test.log` | pending |
| SCN-1.7-01 | SCN-1.7 | `README.md`, `core/PLANNING_METHODOLOGY.md`, `templates/` | `docs/validation/scn-1.7/motto-diff.md` | pending |
| SCN-2.1-01 | SCN-2.1 | upstream: `astaire/src/collections/governance_authoring.py` | `docs/validation/scn-2.1/collection-scan.log` | pending |
| SCN-2.2-01 | SCN-2.2 | `.claude/settings.json` | `docs/validation/scn-2.2/hook-trigger.log` | pending |
| SCN-2.3-01 | SCN-2.3 | `raw/`, `db/memory_palace.db` | `docs/validation/scn-2.3/first-ingest.log` | pending |
| SCN-2.4-01 | SCN-2.4 | `runbooks/RELEASE_PROCESS.md`, `docs/releases/` | `docs/releases/v0.6.0/evidence-bundle.md` | released |
| SCN-3.1-01 | SCN-3.1 | `docs/planning/pool_questions/phase-3-graphify-spike.md`, `docs/planning/board/committee-review-packet-2026-04-20.md` | Board adopted 2026-04-20; all 7 decisions recorded in packet. Pending human sign-off commit. | board-adopted |
| SCN-3.2-01 | SCN-3.2 | upstream: `astaire/src/collections/graphify_outputs.py` | `docs/releases/astaire/v0.3.0-bundle.md` | released |
| SCN-3.3-01 | SCN-3.3 | upstream: `astaire/src/ingest_graphify.py`; manifest knobs: `promotionThreshold`, `promotionFloor`, `promotionCeiling`, `autoTune`, `pinnedNodes`, `inferredEdgeThreshold`, `crossRepoAuthority`, `annotateApprovalStatus`; `scripts/validate_graphify.sh` (stale-pin + pattern lint) | `docs/releases/astaire/v0.3.0-bundle.md` | released |
| SCN-3.4-01 | SCN-3.4 | `.gitignore`, `graphify-out/` | `docs/releases/v0.6.0/evidence-bundle.md` | released |
| SCN-3.5-01 | SCN-3.5 | `runbooks/GRAPHIFY_MCP_RUNBOOK.md` | `docs/releases/v0.6.0/evidence-bundle.md` | released |
| SCN-4.0-01 | SCN-4.0 | `adapters/tooling/GRAPHIFY_CONTEXT_ADAPTER.md`, routing grammar fixture | `docs/releases/astaire/v0.3.0-bundle.md` | released |
| SCN-4.1-01 | SCN-4.1 | `templates/BOARD_REVIEW_PACKET_TEMPLATE.md` | `docs/planning/board/committee-review-packet-2026-04-20-release-closeout.md` | released |
| SCN-4.2-01 | SCN-4.2 | `runbooks/BOARD_REVIEW_OPERATIONS.md` updates | `docs/planning/board/committee-review-packet-2026-04-20-release-closeout.md` | released |
| SCN-5.1-01 | SCN-5.1 | `CHANGELOG.md`, `VERSION`, `MIGRATION.md`, `runbooks/COMPATIBILITY_MATRIX.md` | `docs/releases/v0.6.0/evidence-bundle.md` | released |
| SCN-8.2.0-01 | SCN-8.2.0 | `docs/planning/chunks/phase-8.2-chunks.md` | — | pending |
| SCN-8.2.0-02 | SCN-8.2.0 | `docs/planning/pool_questions/phase-8.2-style-adoption.md` | — | pending |
| SCN-8.2.0-03 | SCN-8.2.0 | `docs/planning/phase-8.2-risks.md` | — | pending |
| SCN-8.2.0-04 | SCN-8.2.0 | `docs/planning/phase-8.2-todo.md` | — | pending |
| SCN-8.2.0-05 | SCN-8.2.0 | `.astaire/memory_palace.db` (Phase 8.2 ingest) | Astaire context/query/lint logs | pending |
| SCN-8.2.1-01 | SCN-8.2.1 | `docs/planning/evaluations/p10-and-cockpitvm-style-eval.md` | memo on disk; agency-string grep zero outside §Sources; Astaire lint 0/0 | drafted |
| SCN-8.2.2-01 | SCN-8.2.2 | `core/CODE_IMPLEMENTATION_COMPLEXITY_GOVERNANCE.md` | Board adopted 2026-05-17 in `docs/planning/board/committee-virtual-meeting-scn-8-2-2-p10-adoption-2026-05-17.md`; packet outcome recorded in `docs/planning/board/committee-review-packet-2026-05-17-scn-8-2-2.md`. | board-adopted |
| SCN-8.2.3-01 | SCN-8.2.3 | `adapters/profiles/CockpitVM_Embedded_Style.md` | File on disk with all 11 section groups; pointer rule (P10 #9) present here and absent from `core/CODE_IMPLEMENTATION_COMPLEXITY_GOVERNANCE.md`; `grep -niE "nasa\|jpl\|goddard"` and `grep -n "raw/"` both return 0; `scripts/validate_governance.sh` exits 0 (17/17 PASS); `.astaire/astaire lint` 0/0. Astaire auto-registration deferred to follow-up (`adapters/profiles/` not in `governance_authoring` plugin path-to-type table). | drafted |
| SCN-8.2.4-01 | SCN-8.2.4 | `adapters/profiles/EMBEDDED_PROFILE.md` | §Required Style + §Fail-Closed Release Gate added; manifest key `evidence.embeddedVerificationChecklistPath` named; `scripts/validate_governance.sh` exits 0. | drafted |
| SCN-8.2.4-02 | SCN-8.2.4 | `validation/CONSISTENCY_RULES.md` (Contract Rules §14); `scripts/validate_governance.sh` (Python gate block); fixtures `validation/fixtures/{production,mvp,embedded-missing-evidence}/` + `contracts/governance-manifest.example.yaml` | Positive gate iterates example + prototype + mvp + production manifests and rejects embedded-profile manifests missing the key OR non-embedded manifests carrying it; negative fixture shape (embedded profile + key absent) proven by a dedicated check; stub checklist files present under each embedded-profile manifest's directory. | drafted |
| SCN-8.2.4-03 | SCN-8.2.4 | `scripts/check_agency_strings.sh` + `validation/CONSISTENCY_RULES.md` (Contract Rules §15) | rg `-i 'nasa\|jpl\|goddard'` over `core/` and `adapters/profiles/`; invoked from `scripts/validate_governance.sh`. **Superseded:** retired at SCN-8.3.2 per OPP-8.2-004 closure — the script and per-pass sweep are removed; §15 now read as SHOULD-level review-time policy. The one-time repo-wide sweep at SCN-8.2.4 sign-off remains the audit baseline. | superseded |
| SCN-8.2.5-01 | SCN-8.2.5 | `docs/planning/board/committee-review-packet-2026-05-18-scn-8-2-5.md`; `docs/planning/board/committee-virtual-meeting-scn-8-2-5-phase-signoff-2026-05-18.md`; `docs/planning/signoffs.md` (Phase 8.2 row dated) | Board adopted 2026-05-18 at MTG-0003 (DEC-0003/DEC-0004 Adopted); Will Larson session chair (BM-012, expert-informed simulation); 0 open critical findings; FND-0007/0009/0010 deferred to Phase 8.3+; FND-0008 (R-8.2-05) carried forward; `.astaire/astaire lint` 0/0; immutable trace = signoff commit SHA on `main`. | board-signed-off |
| SCN-8.2.6-01 | SCN-8.2.6 | `core/CODE_IMPLEMENTATION_COMPLEXITY_GOVERNANCE.md` | Commit `01d3f00`; grep `5d47359` / `Cross-Phase In-Flight Coordination` / `chunk-8.1.[0-3]` returns expected hits | closed |
| SCN-8.2.6-02 | SCN-8.2.6 | `docs/planning/phase-8.2-risks.md` (R-8.2-05 + Cross-Phase Risk References appendix) | Commit `01d3f00`; grep `R-8.2-05` / `Cross-Phase Risk References` returns expected hits | closed |
| SCN-8.2.6-03 | SCN-8.2.6 | `docs/planning/board/committee-opportunity-register-phase-8-2-2026-05-17.md` (OPP-8.2-001) | Commit `01d3f00`; opportunity status `closed`; meeting record `docs/planning/board/committee-virtual-meeting-scn-8-2-2-p10-adoption-2026-05-17.md` | closed |
| SCN-8.2.6-04 | SCN-8.2.6 | `docs/planning/phase-8.2-todo.md`, `docs/planning/traceability.md` | Commit `01d3f00`; all SCN-8.2.6 checkboxes ticked with evidence annotations; this row present | closed |
| SCN-8.3.0-01 | SCN-8.3.0 | `docs/planning/chunks/phase-8.3-chunks.md` | Phase 8.3 authoritative chunk plan landed at SCN-8.3.0. | closed |
| SCN-8.3.0-02 | SCN-8.3.0 | `docs/planning/pool_questions/phase-8.3-bootstrap.md` | Gate score `0.0341` ≤ `0.20`; conf `4.0` ≥ `4.0`. | closed |
| SCN-8.3.0-03 | SCN-8.3.0 | `docs/planning/phase-8.3-risks.md` | R-8.3-01..04 + R-8.2-02..05 carry-forward. | closed |
| SCN-8.3.0-04 | SCN-8.3.0 | `docs/planning/phase-8.3-todo.md` | Phase 8.3 running TODO landed at SCN-8.3.0 and completed at SCN-8.3.5. | closed |
| SCN-8.3.0-05 | SCN-8.3.0 | `.astaire/memory_palace.db` (Phase 8.3 ingest) | Astaire scan + lint 0/0 at bootstrap; final scan + lint repeated at SCN-8.3.5. | closed |
| SCN-8.3.1-01 | SCN-8.3.1 | `docs/planning/cross-phase/r-8.2-05-closure-request.md` | Cites SHA `5d47359`, clause name `Cross-Phase In-Flight Coordination (added by SCN-8.2.6):`, and the R-8.2-05 closure criterion; Phase 8.3 cannot close unilaterally. | closed |
| SCN-8.3.2-01 | SCN-8.3.2 | `scripts/validators/governance_gates.py`, `scripts/validate_governance.sh` | Existing PASS set preserved; embedded-profile negative-fixture rejection preserved; agency-string sweep retired as planned. | closed |
| SCN-8.3.3-01 | SCN-8.3.3 | `astaire/` submodule (fractional phase tag + `evaluations/` + `adapters/profiles/` path-to-type entries), submodule pin bump | Submodule commit `c14c12488d1a92aeea813c0001185774981c69d8`; `query --tag phase=8.3` returns sub-phase docs; evaluation and three adapter-profile docs registered. | closed |
| SCN-8.3.4-01 | SCN-8.3.4 | `contracts/governance-manifest.schema.json`, `validation/CONSISTENCY_RULES.md` (§16), `contracts/governance-manifest.example.yaml`, `validation/fixtures/analyzer-capability/` | Positive + negative fixtures pass; R-8.2-02 schema portion landed and downstream closure remains open. | closed |
| SCN-8.3.5-01 | SCN-8.3.5 | `docs/planning/board/committee-review-packet-2026-05-19-scn-8-3-5.md`; `docs/planning/board/committee-virtual-meeting-scn-8-3-5-phase-signoff-2026-05-19.md`; `docs/planning/signoffs.md` (Phase 8.3 row dated) | Board adopted 2026-05-19 at MTG-0004; 0 open critical findings; R-8.2-05 carried forward unless Phase 8.1 reciprocal entry lands; R-8.2-02 downstream adoption watch continues. | closed |
| SCN-9.0-01 | SCN-9.0 | `docs/planning/chunks/phase-9-chunks.md` | Phase 9 authoritative chunk plan landed at SCN-9.0. | pending |
| SCN-9.0-02 | SCN-9.0 | `docs/planning/pool_questions/phase-9-tdr-hardening.md` | Gate score `0.0307` ≤ `0.20`; conf `4.0` ≥ `4.0`. | pending |
| SCN-9.0-03 | SCN-9.0 | `docs/planning/phase-9-risks.md` | R-9-01..05 + R-8.2-02 / R-8.2-05 / R-8.3-03 carry-forward. | pending |
| SCN-9.0-04 | SCN-9.0 | `docs/planning/phase-9-todo.md` | Phase 9 running TO-DO landed at SCN-9.0; ticked progressively through SCN-9.7. | pending |
| SCN-9.0-05 | SCN-9.0 | `.astaire/memory_palace.db` (Phase 9 ingest) | Astaire scan + lint 0/0 at bootstrap; final scan + lint repeated at SCN-9.7. | pending |
| SCN-9.0-06 | SCN-9.0 | `docs/planning/signoffs.md`, `docs/planning/traceability.md` | Phase 9 signoffs row appended (status `pending`); SCN-9.0..SCN-9.7 traceability rows appended (all `pending`). | pending |
| SCN-9.1-01 | SCN-9.1 | `core/MODULARITY_GOVERNANCE.md`, `core/DOMAIN_LANGUAGE_GOVERNANCE.md`, `core/MUTATION_EVIDENCE.md` | Three new core policy documents authored per Phase 9 chunk plan. | pending |
| SCN-9.1-02 | SCN-9.1 | `core/AI_ASSISTED_TDR_METHODOLOGY.md` (§TDR-RGM); `core/PLANNING_METHODOLOGY.md` (§Find-Gaps Loop, §Chunk Splitting); `core/BOARD_REVIEW_GOVERNANCE_METHODOLOGY.md` (test-design lens); `core/CODE_IMPLEMENTATION_COMPLEXITY_GOVERNANCE.md` (§Refactor Plan seam/characterisation gate); `core/EVIDENCE_CONTRACT.md` (`mutationReportURI`, `farleyScorecardURI`, `glossaryCoverageURI`) | Five amendments cross-link the three new core docs from SCN-9.1-01. | pending |
| SCN-9.1-03 | SCN-9.1 | `.astaire/memory_palace.db` (post-SCN-9.1 scan) | Astaire scan + lint 0/0; advisory marker in `MUTATION_EVIDENCE.md` grep-verifiable. | pending |
| SCN-9.2-01 | SCN-9.2 | `contracts/governance-manifest.schema.json`; `contracts/governance-manifest.example.yaml` | `analyzers.mutation`, `analyzers.domainGlossary`, `analyzers.architectureFitness` blocks added (OPTIONAL at v1); example manifest populated. | closed (schema + example landed; `bash scripts/validate_governance.sh` green) |
| SCN-9.2-02 | SCN-9.2 | `validation/CONSISTENCY_RULES.md` (§17–§19); `scripts/validators/{mutation_threshold,glossary_coverage,architecture_fitness}.py`; `scripts/validate_governance.sh` | Tier-gated required-presence rules; validators callable as modules and invoked by the shell driver. | closed (§17/§18/§19 authored; three validators per-manifest sweep wired into validate_governance.sh) |
| SCN-9.2-03 | SCN-9.2 | `validation/fixtures/{mutation,glossary,architecture}/` | Positive + negative fixtures pass per validator; low-tier omission permitted, medium/high-tier omission rejected. | closed (positive + 2 negatives per analyzer; run.sh sweeps PASS) |
| SCN-9.2-04 | SCN-9.2 | `astaire/` submodule + this repo's submodule pin SHA | Three new path-to-type entries (`docs/evidence/mutation/`, `docs/evidence/farley/`, `docs/glossary/`); pin bump after local `.astaire/astaire startup` success. | closed (astaire pin bumped to `a8dccbb`; mutation-report/farley-scorecard/domain-glossary scan rules registered) |
| SCN-9.3-01 | SCN-9.3 | `adapters/providers/claude/skills/{tdd,mutation-testing,test-design-reviewer,find-gaps,hexagonal-architecture,domain-driven-design,finding-seams,characterisation-tests,story-splitting}/SKILL.md` | Nine skill docs on disk; each opens with its core-policy source-of-truth pointer (Q4 authority boundary). | closed (nine SKILL.md files authored; each opens with a `**Source of truth:**` line citing the relevant `core/` document; three slash commands also authored under `adapters/providers/claude/commands/`) |
| SCN-9.3-02 | SCN-9.3 | grep audit over `adapters/providers/claude/skills/` | `grep -nE '\b(MUST\|SHOULD\|MAY)\b'` returns only quoted references back to `core/` documents (R-9-03 mitigation). | closed (grep returns zero matches under `adapters/providers/claude/`; quoted directives reproduce the source-of-truth lowercase prose) |
| SCN-9.3-03 | SCN-9.3 | `astaire/` submodule (`governance_authoring` plugin); `.astaire/memory_palace.db` | `adapters/providers/claude/skills/` path-to-type entry registers the nine docs as `provider-skill`. | closed (submodule commit `c14b7e5` on `scn-9.2-path-types`; pin bumped in this repo; `.astaire/astaire query -t provider-skill` returns 9) |
| SCN-9.3-04 | SCN-9.3 | Per-skill smoke artifacts attached to SCN-9.3 evidence bundle | Each skill loaded and produced one artifact it describes against `astaire/` or a fixture. | closed (`docs/evidence/scn-9-3-skills-smoke/README.md` summarises all nine smokes; full Cosmic Ray + Farley + seam map + characterisation runs land in SCN-9.4 / SCN-9.5) |
| SCN-9.4-01 | SCN-9.4 | `docs/glossary/{governance-authoring,memory-palace,validation,adapters}.md` | Four bounded-context glossaries on disk; registered as `domain-glossary` (4 docs registered by Astaire scan in SCN-9.4 startup; collection plugin emits `Registered document 'Adapters'`, `'Governance Authoring'`, `'Memory Palace'`, `'Validation'`). | closed |
| SCN-9.4-02 | SCN-9.4 | `docs/evidence/seam-maps/astaire-seam-map.md` | Seam map authored from `finding-seams` skill against `astaire/`; enumerates SQLite, FTS5, pytest-fixture, monkeypatch, and filesystem seams; identifies SCN-9.4 PILOT scope. | closed |
| SCN-9.4-03 | SCN-9.4 | `astaire/src/domain/claims/` (refactored I/O-free package), `astaire/src/adapters/sqlite/` (port implementations), `astaire/tests/test_domain_claims.py` (port fakes), `scripts/validators/architecture_fitness.py` | Claims/projection pilot refactor merged in submodule commit `8eeb71c` on `scn-9.4-claims-projection-pilot`; 372 pytests green; `architecture_fitness.py --audit` exits 0 against the protected `astaire/src/domain/claims/` tree. | closed |
| SCN-9.4-04 | SCN-9.4 | `governance.yaml` (this repo); `validation/architecture-fitness.yaml`; `scripts/validate_governance.sh` | `analyzers.domainGlossary.path=docs/glossary/` and `analyzers.architectureFitness.{rulesPath,engine}` declared; full `validate_governance.sh` exits 0 with `[PASS] Architecture-fitness audit (SCN-9.4 forbidden-import check)` plus §18 gate `[PASS]`. | closed |
| SCN-9.5-01 | SCN-9.5 | `astaire/cosmic-ray.toml`; `docs/evidence/mutation/astaire-claims-projection-2026-05-20.md` | First Cosmic Ray baseline pass registered as `mutation-report`; Cosmic Ray 8.4.6 result is 70 total, 37 killed, 33 equivalent candidates; raw score 52.86%, equivalent-adjusted 100.00% if SCN-9.5-EQ-001 is accepted. | closed |
| SCN-9.5-02 | SCN-9.5 | `docs/evidence/farley/astaire-pytest-2026-05-20.md` | Farley scorecard registered; eight properties scored; average 4.00/5. | closed |
| SCN-9.5-03 | SCN-9.5 | `docs/evidence/seam-maps/astaire-characterisation-suite.md`; `astaire/tests/test_characterisation_phase9.py`; `astaire/pyproject.toml` | Characterisation suite for ingest, FTS, and CLI on disk; tests carry `@pytest.mark.characterisation`; marker registered; focused suite green. | closed |
| SCN-9.5-04 | SCN-9.5 | `docs/planning/board/threshold-ratification-proposal-scn-9-7.md` | Proposal cites SCN-9.5 baseline numbers and recommends DEC-0005 adopt-as-proposed with SCN-9.5-EQ-001 equivalent-mutant bundle acceptance. | closed |
| SCN-9.6-01 | SCN-9.6 | `runbooks/MUTATION_TESTING.md`; `runbooks/GLOSSARY_AUTHORING.md`; `runbooks/TEST_DESIGN_REVIEW.md` | Three operational runbooks on disk and Astaire-registered; each cites `core/` as source of authority. | closed |
| SCN-9.6-02 | SCN-9.6 | `templates/MIGRATION_PHASE_9.md`; `templates/ANALYZERS_PHASE_9_TEMPLATE.yaml`; `templates/DOMAIN_GLOSSARY_CONTEXT_TEMPLATE.md` | Migration note + analyzer block stub + glossary stub on disk; migration dry-run passes `validate_governance.sh`. | closed |
| SCN-9.6-03 | SCN-9.6 | `README.md` (§Governance Principles cross-references) | README updated with cross-references to the three new runbooks. | closed |
| SCN-9.7-01 | SCN-9.7 | `docs/planning/board/committee-review-packet-2026-05-20-scn-9-7.md`; `docs/planning/board/committee-virtual-meeting-scn-9-7-phase-signoff-2026-05-20.md`; `docs/planning/signoffs.md`; `core/MUTATION_EVIDENCE.md`; `validation/CONSISTENCY_RULES.md` §17 | Board adopted Phase 9; DEC-0005 ratified thresholds and accepted SCN-9.5-EQ-001; advisory marker removed; §17 and `mutation_threshold.py` flipped fail-closed; validation exits 0 with strict manifests declaring `analyzers.mutation`. | closed |
| SCN-10.0-01 | SCN-10.0 | `docs/planning/chunks/phase-10-chunks.md` | Phase 10 chunk plan landed with SCN-10.0..SCN-10.10 sequencing. | done |
| SCN-10.0-02 | SCN-10.0 | `docs/planning/pool_questions/phase-10-codegraph.md` | Pool questions landed with gate score `0.0287` and confidence `4.10`. | done |
| SCN-10.0-03 | SCN-10.0 | `docs/planning/phase-10-risks.md` | Phase 10 risk log landed with R-10-01..04 and inherited monitor-lane risks. | done |
| SCN-10.0-04 | SCN-10.0 | `docs/planning/phase-10-todo.md` | Phase 10 running TO-DO landed and was completed through SCN-10.10. | done |
| SCN-10.0-05 | SCN-10.0 | `.astaire/memory_palace.db` (Phase 10 ingest) | Astaire scan/startup/lint evidence recorded during Phase 10 execution and closeout. | done |
| SCN-10.0-06 | SCN-10.0 | `docs/planning/signoffs.md`; `docs/planning/traceability.md` | Phase 10 signoff row and SCN-10.0..SCN-10.10 traceability rows are present. | done |
| SCN-10.1-01 | SCN-10.1 | `core/CODE_INTELLIGENCE_GOVERNANCE.md` | New core policy on disk with two-tier doctrine, code-intelligence bounded-context glossary entries, path-scope contract, freshness rule, and evidence URI definitions. | done |
| SCN-10.1-02 | SCN-10.1 | `core/EVIDENCE_CONTRACT.md` (`codegraphIndexFreshnessURI`, `codegraphImageDigestURI`) | Evidence URI fields registered under validation evidence; release evidence includes CG fields when the release manifest declares CG. | done |
| SCN-10.1-03 | SCN-10.1 | `core/AUTONOMOUS_DELIVERY_GOVERNANCE.md` (§evidence Tier-2 optional-capability note) | Artifact-first execution now declares CG as optional at v1 and forbids required-presence failures when CG is absent. | done |
| SCN-10.1-04 | SCN-10.1 | `.astaire/memory_palace.db` (SCN-10.1 ingest); cross-reference resolution via `astaire query` | `.astaire/astaire scan --root .` registered `CODE Intelligence Governance`; `.astaire/astaire query --fts "CODE Intelligence Governance"`, `--fts "Evidence Contract"`, and `--fts "Autonomous Delivery Governance"` each resolve; `.astaire/astaire lint` reports 0 warnings, 0 errors. | done |
| SCN-10.2-01 | SCN-10.2 | `templates/codegraph/Dockerfile` | Multi-stage CodeGraph image template added; base pinned to `node:20-alpine@sha256:fb4cd12c85ee03686f6af5362a0b0d56d50c58a04632e6c0fb8363f609372293`; runtime sets `USER 10001:10001`, `NODE_OPTIONS=--disable-proto=delete`, and `ENTRYPOINT ["node", "/app/dist/bin/codegraph.js"]`. | done |
| SCN-10.2-02 | SCN-10.2 | `templates/codegraph/Makefile.snippet` | `codegraph-image` target now defaults to host-platform build for local docker-driver verification, with opt-in multi-arch/attested mode via `CODEGRAPH_MULTI_PLATFORM=1`; evidence writes to `.codegraph/image.digest` plus `.codegraph/evidence/sbom.spdx.json`. | done |
| SCN-10.2-03 | SCN-10.2 | reproducible-digest evidence under `docs/validation/scn-10.2/` | Two consecutive host-platform runs with fixed `SOURCE_DATE_EPOCH` produced the same digest `sha256:8755b3e13adb17159e0154e750f0af56d2159ffb7847818c6871c2c3ddc3ded1`. | done |
| SCN-10.2-04 | SCN-10.2 | `.codegraph/evidence/sbom.spdx.json` (fixture) | SBOM file emitted alongside the digest and records the image package reference. | done |
| SCN-10.2-05 | SCN-10.2 | `docker inspect` log under `docs/validation/scn-10.2/` | Static image declaration sets `USER 10001:10001`; runtime hardening keeps `CapAdd` empty. | done |
| SCN-10.3-01 | SCN-10.3 | `templates/codegraph/scripts/codegraph-mcp` | POSIX wrapper on disk; `sh -n` exits 0; `--help` documents runtime/source/digest/platform/volume overrides. | done |
| SCN-10.3-02 | SCN-10.3 | `templates/codegraph/scripts/codegraph-mcp.cmd` | Windows wrapper on disk with matching runtime detection, digest resolution, hardening flags, read-only source mount, and named `.codegraph/` volume. | done |
| SCN-10.3-03 | SCN-10.3 | wrapper runtime auto-detection + `ADG_CONTAINER_RUNTIME` override (in-script) | `codegraph-mcp` detects `podman` → `docker` → `nerdctl`; `/bin/echo` override dry-run recorded in `docs/validation/scn-10.3/wrapper-static-check.md`. | done |
| SCN-10.3-04 | SCN-10.3 | hardening-matrix flags applied (verified by `docker inspect`) | Static dry-run emits every required runtime flag and mount; live Docker inspect confirms read-only rootfs, `NetworkMode=none`, `CapDrop=["ALL"]`, no-new-privileges, pids/memory/cpu/nofile limits, `IpcMode=none`, host UID/GID user, read-only source bind, and named `.codegraph/` volume. Evidence: `docs/validation/scn-10.3/wrapper-static-check.md`. | done |
| SCN-10.3-05 | SCN-10.3 | network-isolation evidence under `docs/validation/scn-10.3/` (outbound-fetch failure) | Live wrapper run exits 0 for a deliberate outbound `fetch('https://example.com')` failure under `--network=none`. Evidence: `docs/validation/scn-10.3/network-isolation.md`. | done |
| SCN-10.4-01 | SCN-10.4 | `templates/codegraph/.mcp.json.fragment` | Wrapper-based `codegraph` MCP server fragment added with `.codegraph/image.digest` and `localhost/codegraph-mcp` env pins. | done |
| SCN-10.4-02 | SCN-10.4 | `templates/codegraph/.codegraphignore` | Ignore template excludes common ADG submodule paths, `docs/`, build/cache output, dependencies, and secret-bearing paths; glob test confirms ADG path denial. `raw/` is not excluded by default after v1.1.5 consumer feedback. | done |
| SCN-10.4-03 | SCN-10.4 | `templates/codegraph/CLAUDE.md.fragment` | Tier-2 stanza added in Astaire idiom: Astaire-first governance reads, lightweight CodeGraph navigation, Explore-agent `_explore`/`_context` guidance, and native-tool fallback when stale or unavailable. | done |
| SCN-10.4-04 | SCN-10.4 | `templates/codegraph/settings.json.fragment` | Settings fragment added with eight `mcp__codegraph__*` allow entries for search, callers, callees, impact, context, explore, file context, and diff context. | done |
| SCN-10.4-05 | SCN-10.4 | `templates/codegraph/PLAN_B_LSDF.md` | Reference-only Plan B added for Python-only/no-Docker consumers; points upstream material to `raw/lsdf-core/` and avoids normative ADG policy language. | done |
| SCN-10.5-01 | SCN-10.5 | `adapters/providers/claude/CODEGRAPH.md` | Claude CodeGraph adapter spec on disk; source-of-truth pointer cites `core/CODE_INTELLIGENCE_GOVERNANCE.md`; maps CG use to Claude MCP/settings/templates and evidence URI constraints. | done |
| SCN-10.5-02 | SCN-10.5 | `adapters/providers/codex/CODEGRAPH.md` | Codex CodeGraph adapter spec on disk; source-of-truth pointer cites `core/CODE_INTELLIGENCE_GOVERNANCE.md`; maps CG use to `AGENTS.md`/MCP conventions and evidence URI constraints. | done |
| SCN-10.5-03 | SCN-10.5 | Explore-agent prompt addendum byte-identical (verified by `diff`) | Addendum blocks between `CODEGRAPH_EXPLORE_ADDENDUM_START` and `CODEGRAPH_EXPLORE_ADDENDUM_END` compare cleanly by `diff`; block forbids unnecessary re-Read of CG-returned files, gives narrow budget guidance, and names native-tool fallback path. | done |
| SCN-10.6-01 | SCN-10.6 | `.gitmodules`; repository index | Graphify submodule removed from `.gitmodules` and the repository index. | done |
| SCN-10.6-02 | SCN-10.6 | `scripts/`; `validation/fixtures/` | Graphify wrapper, validator, fallback installer, and graphify-specific fixtures removed. | done |
| SCN-10.6-03 | SCN-10.6 | `contracts/governance-manifest.schema.json`; `contracts/governance-manifest.example.yaml` | Governance manifest contract no longer declares or examples a `graphify` object; consistency rules forbid reintroduction. | done |
| SCN-10.6-04 | SCN-10.6 | `README.md`; `runbooks/`; `core/` | Active ADG docs no longer instruct consumers to install or invoke Graphify; code intelligence routes through Astaire, optional CodeGraph, RTK, and native tools. | done |
| SCN-10.7-01 | SCN-10.7 | `scripts/validate_codegraph_wiring.sh` | Consumer-side Bash validator added with `[PASS]`/`[FAIL]` output; checks `.mcp.json` wrapper invocation, image digest presence/host inspect match, `.codegraphignore` ADG denial, `.codegraph/` freshness, and SBOM evidence. | done |
| SCN-10.7-02 | SCN-10.7 | `validation/fixtures/codegraph/positive/` | Positive fixture passes through `validation/fixtures/codegraph/run.sh` using a fixture runtime for deterministic image-inspect output. | done |
| SCN-10.7-03 | SCN-10.7 | `validation/fixtures/codegraph/negative-*/` | Negative fixtures cover missing MCP server, raw `npx`, missing digest, missing ignore file, stale index, and missing SBOM, each asserting the matching failure line. | done |
| SCN-10.8-01 | SCN-10.8 | `scripts/validate_codegraph_wiring.sh` (denylist block) | Validator inspects raw `.mcp.json` plus CodeGraph command/args/env values and fails closed on `--privileged`, `--network=host`, `--pid=host`, `--ipc=host`, `--cap-add`, `--security-opt seccomp=unconfined`, `/var/run/docker.sock`, `/run/docker.sock`, `:latest`, and raw `npx codegraph`. | done |
| SCN-10.8-02 | SCN-10.8 | `validation/fixtures/codegraph/negative-*/` (per denylist entry) | Ten SCN-10.8 negative fixtures added: `negative-privileged`, `negative-network-host`, `negative-pid-host`, `negative-ipc-host`, `negative-cap-add`, `negative-seccomp-unconfined`, `negative-var-run-docker-sock`, `negative-run-docker-sock`, `negative-latest-image`, and `negative-raw-npx-codegraph`; positive fixture remains clean. | done |
| SCN-10.8-03 | SCN-10.8 | validator exit-code matrix evidence under `docs/validation/scn-10.8/` | `bash validation/fixtures/codegraph/run.sh` exits 0 after asserting positive pass and each denylist fixture non-zero with matching diagnostic. Evidence: `docs/validation/scn-10.8/fixture-matrix.md`. | done |
| SCN-10.9-01 | SCN-10.9 | `runbooks/RELEASE_PROCESS.md` (CG freshness gate referencing SCN-10.1 URIs) | CodeGraph Tier-2 releases now fail closed unless `codegraphIndexFreshnessURI`, `codegraphImageDigestURI`, declared CG path scope, and checker identifier are present in release evidence. | done |
| SCN-10.9-02 | SCN-10.9 | `runbooks/RELEASE_PROCESS.md` (pilot evidence-contract section for R-10-04) | CockpitVM pilot evidence contract now records release metadata, corpus identifier, baseline/pilot token counts, baseline/pilot tool-call counts, deltas, and corpus/runtime notes; format only, not evidence itself. | done |
| SCN-10.9-03 | SCN-10.9 | `.astaire/memory_palace.db` (SCN-10.9 ingest); `astaire lint` 0/0 | Astaire startup refreshed the L0 cache and lint now reports 0 warnings, 0 errors. | done |
| SCN-10.10-01 | SCN-10.10 | `docs/planning/board/committee-review-packet-2026-05-23-scn-10-10.md` | Board packet records Phase 10 evidence, SCN-10.2 green reproducible-build evidence, and the fine-tooth re-review findings. | done |
| SCN-10.10-02 | SCN-10.10 | `docs/planning/board/committee-virtual-meeting-scn-10-10-phase-signoff-2026-05-23.md` | Board meeting record ratifies Phase 10 after accepting fine-tooth findings FND-0028..0034, closes R-10-01, and carries R-10-02/03/04 to monitor lane. | done |
| SCN-10.10-03 | SCN-10.10 | `docs/planning/signoffs.md` (Phase 10 row flipped to `ratified`) | Phase 10 row now dated 2026-05-23 with MTG-0006 continuity, fine-tooth review reference, and monitor-lane dispositions. | done |
| SCN-10.10-04 | SCN-10.10 | `docs/planning/traceability.md` (SCN-10.0..SCN-10.10 all `done`) | Traceability closes SCN-10.0..SCN-10.10 after the fine-tooth review corrected stale SCN-10.0 pending rows. | done |
| SCN-10.10-05 | SCN-10.10 | `docs/planning/phase-10-risks.md` (R-10-01 closed; R-10-02/03/04 monitor lane) | R-10-01 closed at sign-off; downstream-adoption and pilot risks remain monitor-lane items. | done |
| SCN-12.0-01 | SCN-12.0 | `docs/planning/chunks/phase-12-chunks.md` | Phase 12 chunk plan | complete |
| SCN-12.0-02 | SCN-12.0 | `docs/planning/pool_questions/phase-12-launch-readiness.md` | Pool Q1–Q8 resolved | complete |
| SCN-12.0-03 | SCN-12.0 | `docs/planning/phase-12-risks.md` | Phase 12 risk log | complete |
| SCN-12.0-04 | SCN-12.0 | `docs/planning/phase-12-todo.md` | Phase 12 TO-DO | complete |
| SCN-12.0-05 | SCN-12.0 | `.astaire/memory_palace.db` | `astaire query --tag phase=12` | complete |
| SCN-12.1-01 | SCN-12.1 | remote `archive/*` refs | `docs/validation/scn-12.1/archive-refs.md` | complete |
| SCN-12.1-02 | SCN-12.1 | local branches | `docs/validation/scn-12.1/archive-refs.md` | complete |
| SCN-12.2-01 | SCN-12.2 | `LICENSE` | `gh repo view --json licenseInfo` | complete |
| SCN-12.2-02 | SCN-12.2 | `CHANGELOG.md`, `README.md` | relicensing note | complete |
| SCN-12.2-03 | SCN-12.2 | `CONTRIBUTING.md`, `SECURITY.md`, `CITATION.cff` | files present | complete |
| SCN-12.3-01 | SCN-12.3 | `scripts/validate_bootstrap.sh` | `docs/validation/scn-12.3/` | complete |
| SCN-12.3-02 | SCN-12.3 | `scripts/validate_bootstrap.sh` | `docs/validation/scn-12.3/` | complete |
| SCN-12.3-03 | SCN-12.3 | `scripts/validate_bootstrap.sh` | `docs/validation/scn-12.3/` | complete |
| SCN-12.3-04 | SCN-12.3 | `docs/releases/v1.2.1/` | evidence bundle on `main` | complete |
| SCN-12.4-01 | SCN-12.4 | `runbooks/COMPATIBILITY_MATRIX.md` | tag/row diff | complete |
| SCN-12.4-02 | SCN-12.4 | `CHANGELOG.md` | tag/section/release diff | complete |
| SCN-12.4-03 | SCN-12.4 | issue #3 | closing comment | complete |
| SCN-12.4-04 | SCN-12.4 | issue #1 | triage comment | complete |
| SCN-12.5-01 | SCN-12.5 | cms-pm/astaire `src/collections/ai_dev_governance.py` | Astaire PR | complete |
| SCN-12.5-02 | SCN-12.5 | cms-pm/astaire `tests/test_collections.py` | `uv run pytest` | complete |
| SCN-12.5-03 | SCN-12.5 | cms-pm/astaire releases | `gh release list -R cms-pm/astaire` | complete |
| SCN-12.6-01 | SCN-12.6 | `runbooks/ASTAIRE_ACCESS.md`, `CLAUDE.md` | diff vs archive branch | complete |
| SCN-12.6-02 | SCN-12.6 | `README.md` | first-screen review | complete |
| SCN-12.6-03 | SCN-12.6 | `AGENTS.md` | file present | complete |
| SCN-12.6-04 | SCN-12.6 | GitHub topics | `gh repo view --json repositoryTopics` | complete |
| SCN-12.7-01 | SCN-12.7 | `docs/releases/v1.3.0/` | release evidence bundle | complete |
| SCN-12.7-02 | SCN-12.7 | `governance.yaml`, `VERSION` | versions equal | complete |
| SCN-12.7-03 | SCN-12.7 | book citation report | `docs/validation/scn-12.7/` | complete |
| SCN-12.7-04 | SCN-12.7 | rename follow-on issue | issue link | complete |
| SCN-12.7-05 | SCN-12.7 | `docs/planning/signoffs.md` | human sign-off | complete |
| SCN-12.8-01 | SCN-12.8 | `.claude/`, `.gitignore` | `git ls-files` | complete |
| SCN-12.8-02 | SCN-12.8 | `.gitattributes` | `git archive HEAD` listing | complete |
| SCN-12.8-03 | SCN-12.8 | `README.md` badges | badge SVG titles | complete |
| SCN-12.8-04 | SCN-12.8 | `docs/releases/v1.3.1/` | release evidence | complete |
| SCN-13.0-01 | SCN-13.0 | `docs/planning/chunks/phase-13-chunks.md` | file present | complete |
| SCN-13.0-02 | SCN-13.0 | `docs/planning/pool_questions/phase-13-consumer-fold-back.md` | file present | complete |
| SCN-13.0-03 | SCN-13.0 | `docs/planning/phase-13-risks.md` | file present | complete |
| SCN-13.0-04 | SCN-13.0 | `docs/planning/phase-13-todo.md` | file present | complete |
| SCN-13.0-05 | SCN-13.0 | Astaire projection | `astaire query --tag phase=13` | pending |
| SCN-13.0-06 | SCN-13.0 | pool §Ambiguity | separate-checker strict score | pending |
| SCN-13.1-01 | SCN-13.1 | cms-pm/astaire `tests/test_collections.py`, `tests/test_registry.py` | red-before / green-after run | pending |
| SCN-13.1-02 | SCN-13.1 | cms-pm/astaire `src/collections/ai_dev_governance.py`, `src/registry.py` | `uv run pytest` | pending |
| SCN-13.1-03 | SCN-13.1 | `VERSION`, `governance.yaml`, `contracts/governance-manifest.example.yaml`, `validation/fixtures/{mvp,prototype,production}/governance.yaml` | diff | pending |
| SCN-13.1-04 | SCN-13.1 | `docs/releases/v1.3.2/` | release evidence | pending |
| SCN-13.1-05 | SCN-13.1 | consumer re-pin | consumer `astaire scan` log | pending |
| SCN-13.1-06 | SCN-13.1 | tags + GitHub Releases | `gh release list` | pending |
| SCN-13.2-01 | SCN-13.2 | per chunk brief | per chunk plan | planned |
| SCN-13.2-02 | SCN-13.2 | per chunk brief | per chunk plan | planned |
| SCN-13.2-03 | SCN-13.2 | per chunk brief | per chunk plan | planned |
| SCN-13.2-04 | SCN-13.2 | per chunk brief | per chunk plan | planned |
| SCN-13.2-05 | SCN-13.2 | per chunk brief | per chunk plan | planned |
| SCN-13.2-06 | SCN-13.2 | release | release checklist evidence | planned |
| SCN-13.3-01 | SCN-13.3 | per chunk brief | per chunk plan | planned |
| SCN-13.3-02 | SCN-13.3 | per chunk brief | per chunk plan | planned |
| SCN-13.3-03 | SCN-13.3 | per chunk brief | per chunk plan | planned |
| SCN-13.3-04 | SCN-13.3 | per chunk brief | per chunk plan | planned |
| SCN-13.3-05 | SCN-13.3 | per chunk brief | per chunk plan | planned |
| SCN-13.3-06 | SCN-13.3 | release | release checklist evidence | planned |
| SCN-13.4-01 | SCN-13.4 | per chunk brief | per chunk plan | planned |
| SCN-13.4-02 | SCN-13.4 | per chunk brief | per chunk plan | planned |
| SCN-13.4-03 | SCN-13.4 | per chunk brief | per chunk plan | planned |
| SCN-13.4-04 | SCN-13.4 | per chunk brief | per chunk plan | planned |
| SCN-13.4-05 | SCN-13.4 | per chunk brief | per chunk plan | planned |
| SCN-13.4-06 | SCN-13.4 | release | release checklist evidence | planned |
| SCN-13.5-01 | SCN-13.5 | per chunk brief | per chunk plan | planned |
| SCN-13.5-02 | SCN-13.5 | per chunk brief | per chunk plan | planned |
| SCN-13.5-03 | SCN-13.5 | per chunk brief | per chunk plan | planned |
| SCN-13.5-04 | SCN-13.5 | per chunk brief | per chunk plan | planned |
| SCN-13.5-05 | SCN-13.5 | per chunk brief | per chunk plan | planned |
| SCN-13.5-06 | SCN-13.5 | release | release checklist evidence | planned |
| SCN-13.6-01 | SCN-13.6 | per chunk brief | per chunk plan | planned |
| SCN-13.6-02 | SCN-13.6 | per chunk brief | per chunk plan | planned |
| SCN-13.6-03 | SCN-13.6 | per chunk brief | per chunk plan | planned |
| SCN-13.6-04 | SCN-13.6 | per chunk brief | per chunk plan | planned |
| SCN-13.6-05 | SCN-13.6 | per chunk brief | per chunk plan | planned |
| SCN-13.6-06 | SCN-13.6 | release | release checklist evidence | planned |
| SCN-13.7-01 | SCN-13.7 | `docs/planning/signoffs.md` | sign-off row | planned |
| SCN-13.7-02 | SCN-13.7 | this table | every row linked | planned |
| SCN-13.7-03 | SCN-13.7 | each minor's chunk plan | strict close or stop record | planned |
