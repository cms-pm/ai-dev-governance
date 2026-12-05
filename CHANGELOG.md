# Changelog

All notable changes to this governance repository are documented in this file.

## [Unreleased]

## [1.3.2] - 2026-11-27

### Scope
Patch (SCN-13.1, Phase 13). Bumps the bundled Astaire so a collection scan
tolerates binary or non-UTF-8 files under scanned planning paths. No change
to `core/` doctrine, contracts or the manifest schema.

### Changed
- Bumped the bundled Astaire submodule from `v0.6.3` (`e6a7737`) to
  `v0.6.4` (`4e0a93e`): the `ai-dev-governance` collection scan skips unreadable, binary
  or non-UTF-8 files (logged at INFO) instead of aborting on the first one,
  and `sync`/context assembly decode registered files lossily, so a file
  that later turns binary no longer crashes them. A consumer with a
  committed photo in its planning tree could not scan at all before this.
- `VERSION`, this repository's `governance.yaml`, the example manifest and
  the three validation fixtures now carry `v1.3.2`.

## [1.3.1] - 2026-10-07

### Scope
Repository presentation patch. No doctrine, contract, validator, or
Astaire-pin change.

### Removed
- A vendored third-party agent-swarm toolkit (`.claude/agents/`,
  `.claude/commands/`, `.claude/helpers/`, `.claude-flow/`, `.swarm/`,
  `.mcp.json`; 238 files) that was never part of ADG. ADG's own Claude
  commands and skills remain in `adapters/providers/claude/`.
- `raw/README.md` from tracking (`raw/` is a local, gitignored corpus).

### Changed
- `.claude/settings.json` now carries only ADG's Astaire hooks (session
  `startup`, post-commit `scan`) as a working example for Claude Code users.
- `README.md`: a "Start here for your tool" table (Claude Code, Codex, any
  other agent) and a section explaining that `governance.yaml`, `.astaire/`
  and `docs/` are ADG's own governance record rather than part of what a
  consumer adopts.

### Added
- `.gitattributes`: release archives exclude ADG's internal governance record
  (`docs/planning`, `docs/validation`, `docs/evidence`, `docs/governance`,
  `docs/glossary`, `artifacts/`, and tool dot-directories), while
  `docs/releases/` is kept. Markdown counts toward language statistics.
  Submodule consumers are unaffected.

## [1.3.0] - 2026-10-07

### Scope
Launch-readiness release (Phase 12). Relicenses the repository under MIT,
hardens the consumer bootstrap validator, completes the release record, and
repositions the README for first-time readers. No change to `core/` doctrine
or to the manifest schema.

### Changed
- **Relicensed under the MIT License.** The previous `LICENSE` carried an
  "Internal Use Only" notice; every earlier tag is also available under
  MIT. `CODEOWNERS` now names the actual maintainer instead of a placeholder
  team.
- Bumped the bundled Astaire submodule from `v0.6.2` (`505a63b`) to `v0.6.3`
  (`e6a7737`): adds the `test-card` doc type to the `ai-dev-governance`
  collection (`tests/cards/`), promoting frontmatter `id`/`paradigm` to tags
  and skipping `_golden/` snapshots. No schema migration.
- `README.md`: plain-language pitch, badges, "Who This Is For", quickstart
  ahead of the principles; release references are version-agnostic and point
  to `runbooks/COMPATIBILITY_MATRIX.md`.
- This repository's own `governance.yaml` now tracks the current release
  (it had been left at `v1.2.1`).

### Fixed
- `scripts/validate_bootstrap.sh` no longer certifies a consumer with no
  Astaire tentacle (R-11-08): tentacle presence fails closed, the pin check
  emits a verdict on every path, and an executed-check floor (`MIN_CHECKS`)
  catches silent branches.
- `scripts/validate_bootstrap.sh` no longer prints `[PASS]` for a check that
  also failed (R-11-09, checks 1-6). Exit codes were already correct.

### Added
- Root `AGENTS.md` (tool-neutral bootstrap alongside `CLAUDE.md`).
- `CONTRIBUTING.md`, `SECURITY.md`, `CITATION.cff`.
- Test-card read patterns and the `agent_invocation` signpost in
  `runbooks/ASTAIRE_ACCESS.md` and `templates/ASTAIRE_CLI_SNIPPET.md`.
- Release-record back-fill: compatibility-matrix rows for v0.7.1 and
  v1.2.0-v1.2.2, a `[1.2.2]` changelog entry, and `docs/releases/v1.2.1/`.

### Upgrade steps
- Take the new tag and run `git submodule update --init --recursive` so the
  Astaire tentacle moves to `v0.6.3`.
- Set `governanceVersion: v1.3.0` in your `governance.yaml`.
- Re-run `scripts/validate_bootstrap.sh`. A consumer whose Astaire submodule
  was never initialized now **fails** where it previously passed; fix with
  `git submodule update --init --recursive`.

## [1.2.3] - 2026-07-19

### Changed
- Bumped the bundled Astaire submodule from `00b4c9f` (v1.2.2's pin) to
  `v0.6.2` (`505a63b`). Astaire changes carried by this bump, none of which
  alter existing ADG call sites:
  - Phase 9 hexagonal pilot (`src/domain/claims/`, `src/adapters/sqlite/`) and
    a mutation baseline harness — both unwired pilots, no existing call site
    is routed through them.
  - Collection path-to-type entries for Phase 9 evidence and provider-skill
    paths, plus fractional `phase` tag support (`9.2`, `9.4`), so those
    artifacts register with the correct doc-type instead of the default.
  - `lint` no longer reports a false `l0_staleness` error on every run.
  - README and guide updates for the optional claims module and current CLI
    surface.

  This also retires the last consumer-visible trace of Astaire's `v0.5.0` tag,
  which was cut on a branch that never merged to Astaire's `main`. Every ADG
  release from `v1.0.0` through `v1.1.5` pinned that off-mainline commit;
  `v0.6.2` is tagged on `main`.

### Removed
- The bundled `.claude/skills/` tree (30 vendor `SKILL.md` files, −19,477
  lines). These were unrelated third-party tooling artifacts that arrived
  with repo scaffolding and were never referenced by `core/`, `contracts/`,
  `adapters/`, or the runbooks. Several described competing methodology or
  verdict machinery, so removal also eliminates text that could contradict
  ADG core if a consumer agent ingested the tree wholesale.
  `adapters/providers/claude/skills/` (ADG's own adapter skills) is untouched.

### Upgrade steps
- **Run `astaire startup` (or `astaire init`) once after taking this pin,
  before any `scan`/`sync`/`register`.** Astaire v0.6.0 widened `document_fts`
  with a `body` column for opt-in content indexing. The schema ships as
  `CREATE VIRTUAL TABLE IF NOT EXISTS`, so an existing database keeps its
  older three-column table; the rebuild is performed by
  `migrate_document_fts_body_column()`, which runs from `init_db()` and
  therefore only on `init`/`startup`. Skipping this step leaves `scan` failing
  with `sqlite3.OperationalError: no such column: body`. Reproduced and
  verified against a real pre-upgrade database.

### Known findings
- `astaire lint` against this repository now reports `tag_vocabulary_drift`
  warnings (zero errors). These are new advisory signal from the lint added in
  Astaire v0.6.0, not a regression: `stage_produced` is absent from
  `exception-registry` documents while covering other doc-types in the
  `ai-dev-governance` collection. Non-blocking under
  `runbooks/RELEASE_PROCESS.md`; worth reconciling before the next minor.

### Notes
- `v1.2.2` was tagged as an astaire-submodule repin only and did not receive
  a VERSION bump at the time; its entry below was added retroactively.

## [1.2.2] - 2026-07-17

### Changed
- Repinned the bundled Astaire submodule from `ed16f6d` (v0.5.0) to
  `00b4c9f`, an untagged commit on Astaire's `main` carrying opt-in
  content indexing for `--fts` with zero-result diagnostics, and the
  optional claim/entity/relationship/contradiction module. No ADG doctrine,
  contract, or validator change; `VERSION` was not bumped for this tag.

## [1.2.1] - 2026-07-12

### Scope
This is a **completion release** for doctrine scope originally targeted for
`v1.2.0` but deliberately deferred at that time (see the `[1.2.0]` Scope
note above). It ships the gate-design canon and the metrics feedback-loop
doctrine that were out of scope for `v1.2.0`. Like `v1.2.0`, this release
ships doctrine and contracts only — no ADG-side collector, writer, or
validator is shipped for `core/HARNESS_METRICS.md`; enforcement remains a
consumer-side concern, consistent with `core/ACCEPTANCE_INTEGRITY.md`'s
already-established precedent.

### Added
- New `core/GATE_DESIGN.md`: gate/oracle design doctrine — tiered
  `load_bearing`/`refinement` checks with a first-class `PARTIAL` verdict,
  floor-aware/separation-form ratio statistics, noise-relative (>=2 sigma)
  tolerances, mandatory per-check margin reporting, pre-freeze dry-run
  discipline against synthetic good/bad artifacts, and post-freeze
  threshold immutability.
- New `core/HARNESS_METRICS.md`: the metrics feedback system doctrine — six
  metric families (verdict integrity, drift-catch, checker effectiveness,
  harness integrity/gate-mutation, waiver health, leverage/cost), the
  no-silent-zero rule, and a tuning cadence. Doctrine-only; no ADG-side
  collector ships in this release.
- New `contracts/harness-metrics-row.schema.json`: an engine-agnostic,
  independently-versioned (`schemaVersion`) per-row schema for the
  harness-metrics emit contract.
- Added the `harnessMetrics` property to
  `contracts/governance-manifest.schema.json` (optional; mirrors the
  existing `acceptanceIntegrity` property's declare-your-instantiation
  pattern).
- Added an illustrative `harnessMetrics` block to this repo's own
  `governance.yaml`; bumped `governanceVersion` to `v1.2.1`.

### Changed
- Updated the `governance.yaml` comment above `acceptanceIntegrity` that
  previously stated no metrics/feedback-loop block was declared — that
  block now exists (see Added, above).

## [1.2.0] - 2026-07-08

### Scope
This release is a **doctrine and contract release**: it defines the
Specification-Evasion taxonomy, the M1-M4 blocking-mechanism vocabulary, and
the `acceptanceIntegrity` manifest contract. It does **not** ship an
ADG-side validator that enforces those mechanisms — `governance.yaml`'s
`acceptanceIntegrity` block is illustrative-defaults only and is not yet
consumed by any gate in this repo. Enforcement lands as a consumer-side
prototype (see `core/ACCEPTANCE_INTEGRITY.md` §7 placement decision).
Consumers adopting this contract must implement or wire their own gate
before treating it as a live control.

### Added
- New `core/ACCEPTANCE_INTEGRITY.md` covering the Specification-Evasion
  taxonomy, M1-M4 blocking mechanisms, the checker-is-not-the-maker keystone,
  qualified verdicts, forced-waiver terminal states, boundary invariants,
  read-gate-by-tier, and the acceptance trust boundary.

### Changed
- Extended `core/EVIDENCE_CONTRACT.md` with evidence-mode qualified verdicts.
- Extended `core/AUTONOMOUS_DELIVERY_GOVERNANCE.md` with loop primitives,
  checker-is-not-the-maker separation, PASS/WAIVE/FAIL terminal states, and
  hollow-verdict handling.
- Extended `core/PLANNING_METHODOLOGY.md` with `hard`/`predicate`/`antiProxy`
  acceptance fields and the `requirements.lock` artifact.
- Extended `core/MUTATION_EVIDENCE.md` to apply mutation evidence to gates.
- Added the Specification Adherence clause to the Codex and Claude provider
  context adapters.
- Added the optional `requirementsLock` field to the implementation handoff
  schema.
- Added the `acceptanceIntegrity` block, gate state machine, and frozen-paths
  concept to `governance.yaml`, and bumped `governanceVersion` to v1.2.0.
- Added the corresponding `acceptanceIntegrity` property to
  `contracts/governance-manifest.schema.json` (optional, `additionalProperties:
  false` at the root previously left it unrepresentable).
- Extended `validation/CONSISTENCY_RULES.md` to cover the new acceptance
  integrity surface.

### Fixed
- Corrected malformed POSIX bracket expressions in
  `scripts/validate_codegraph_wiring.sh`'s `.mcp.json` denylist checks
  (`--privileged`, `--network=host`, `--cap-add`, docker-sock mounts,
  `:latest` images, raw `npx codegraph`). A pre-existing, unrelated bug: the
  denylist only reliably matched a flagged pattern when it was the last
  element in the `.mcp.json` args array. Bundled into this release for
  release-readiness since `validate_governance.sh` runs this script as part
  of the gate; not part of the v1.2.0 doctrine.

## [1.1.5] - 2026-05-25

### Fixed
- Removed `raw/` from the CodeGraph wrapper's default sanitized-workspace
  exclusions so consumers can index product code or fixture corpora that live
  under a top-level `raw` directory.
- Added lock-contention wait/retry behavior to the CodeGraph wrapper for rapid
  agent-driven calls that can observe delayed `.codegraph/codegraph.lock`
  teardown.

## [1.1.4] - 2026-05-24

### Fixed
- Updated the CodeGraph wrapper to stage a sanitized container `/workspace`
  from the read-only `/workspace-source` bind mount so root `.codegraphignore`
  marker files and out-of-scope governance/docs paths do not cause empty
  indexes in declared-CG consumers.
- Hardened CodeGraph live-status validation to parse JSON status, CLI
  `Files:` status, and MCP `Files indexed:` status, and to fail closed on
  unparseable or zero-index output.
- Stopped treating host `.codegraph/` directory mtime as the freshness source
  for wrapper-backed Docker named-volume indexes; live status is now the
  declared freshness gate for that storage model.

## [1.1.3] - 2026-05-24

### Fixed
- Prepared the CodeGraph named volume before launching the hardened non-root
  container so first consumer init does not require a manual `chown`.
- Updated CodeGraph wiring validation to accept locally loaded SHA-256 image
  IDs without RepoDigests and to fail declared-CG consumers whose live status
  reports an empty index.
- Added bootstrap validation for consumer `governanceVersion` drift against
  the installed ADG submodule version, with an explicit local-exception path.

## [1.1.2] - 2026-05-24

### Added
- Added a consumer-visible CodeGraph contract template and bootstrap/retrofit
  wiring so v1.1.0+ consumers explicitly retain a CG decision record whether
  or not they enable CG.

### Changed
- Bootstrap evidence now reports CodeGraph contract visibility and declaration
  state, and bootstrap validation conditionally runs CG wiring checks only for
  declared-CG consumers.

## [1.1.1] - 2026-05-24

### Fixed
- Corrected the CodeGraph MCP template fragment to invoke the pinned v0.8.0
  CLI with `serve --mcp --no-watch` instead of the unsupported
  `--transport stdio` top-level option.
- Extended the strict Docker MCP direct shape smoke to load the published
  `.mcp.json.fragment` command, args, and env so future fragment/image CLI
  drift fails validation instead of hiding behind a hand-built invocation.

## [1.1.0] - 2026-05-24

### Added
- Phase 10 CodeGraph Tier-2 code-intelligence prescription, including
  rootless container templates, provider adapter specs, consumer wiring
  validator, release-gate evidence fields, and direct MCP shape smoke
  evidence.

### Changed
- Promoted the public consumer baseline to `v1.1.0` with
  `consumer/bootstrap-v1.1.0`.
- Refreshed manifest examples and validation fixtures to `v1.1.0`.
- Kept CodeGraph optional for strict consumers; non-CG consumers remain on
  Astaire plus native repository tools.

### Removed
- Removed Graphify from the active ADG integration surface, including manifest
  support, wrapper/validator scripts, fixtures, and install guidance.

## [1.0.0] - 2026-05-20

### Added
- Phase 9 empirical governance release baseline covering mutation testing,
  glossary/domain-language authoring, test design review, architecture fitness
  declarations, and implementation handoff evidence.
- Release evidence requirements for Astaire v0.5.0 and downstream consumer
  bootstrap validation.

### Changed
- Bumped the bundled Astaire submodule to `v0.5.0` with expanded Phase 9
  collection coverage, governance-authoring indexing, claims/projection
  hexagonal pilot docs, and mutation baseline harness documentation.
- Promoted the public consumer baseline to `v1.0.0` with
  `consumer/bootstrap-v1.0.0`.
- Refreshed manifest examples and validation fixtures to `v1.0.0`.

### Fixed
- Bootstrap pin verification now recognizes compatibility matrix rows that
  publish a human-readable Astaire tag plus the locked SHA in parentheses.

## [0.7.4] - 2026-05-08

### Added
- Core code implementation complexity governance:
  `core/CODE_IMPLEMENTATION_COMPLEXITY_GOVERNANCE.md`.
- Implementation complexity evidence fields in the implementation handoff
  schema and board meeting template.
- Validator checks for strict-baseline code complexity policy carriage.

### Changed
- Strict baseline now requires code implementation complexity governance for
  production code changes.
- Autonomous delivery, TDR, evidence, exception, and operations guidance now
  fail closed when required production-code complexity evidence is missing.
- Manifest examples and validation fixtures were refreshed to `v0.7.4`.

## [0.7.3] - 2026-05-07

### Changed
- Bumped the bundled Astaire submodule to `v0.4.2` so consumer startup can repair legacy `source.source_type` taxonomy constraints without failing on existing foreign-key dependents.

## [0.6.1] - 2026-04-24

### Added
- Graphify lightweight fallback installer: `scripts/install_graphify_fallback.sh`.
- Release guidance for monorepo vs submodule-consumer graphify install paths.

### Changed
- Restored the governance release metadata to the `v0.6.x` line after the `v0.6.0` tag drift.
- Updated the consumer Astaire bootstrap wrapper to reuse the shared `.astaire/.venv` entrypoint in steady state and fall back to `uv sync --frozen --no-dev` only when bootstrap is needed.
- Updated consumer bootstrap templates and runbooks to describe the shared-venv Astaire contract accurately.
- Improved `scripts/run_graphify.sh` failure output so missing graphify installs point to the correct monorepo or submodule path.

## [0.6.0] - 2026-04-19

### Added
- Graphify manifest contract support for promotion/import knobs:
  - `promotionThreshold`
  - `promotionFloor`
  - `promotionCeiling`
  - `autoTune`
  - `pinnedNodes`
  - `inferredEdgeThreshold`
  - `crossRepoAuthority`
  - `annotateApprovalStatus`
- Graphify validation script: `scripts/validate_graphify.sh`.
- Repo-local RTK wrapper at `scripts/rtk-local.sh`.
- Graphify MCP operations runbook: `runbooks/GRAPHIFY_MCP_RUNBOOK.md`.
- Routing grammar documentation for canonical `route:` hand-off lines.

### Changed
- Promoted the root governance manifest to `v0.6.0` and enabled graphify dogfood configuration in this repo.
- Updated graphify adapter guidance to define the routing contract, promotion knobs, and inferred-edge safety floor.
- Updated board packet and board review operations docs to include structural context assembly.
- Updated release and migration guidance for graphify-enabled Astaire routing and validation.
- Normalized RTK repo-local references away from stale wrapper names toward `scripts/rtk-local.sh`.

## [0.5.2] - 2026-04-07

### Added
- Optional consumer overlay convention at `docs/governance/amendments/`.
- Overlay bootstrap template: `templates/GOVERNANCE_AMENDMENTS_README_TEMPLATE.md`.

### Changed
- Updated validator to detect and sanity-check an optional consumer overlay when run from a consuming repository root or with `GOVERNANCE_CONSUMER_ROOT`.
- Updated README, migration, submodule-consumer, and board-review runbooks to document project-local amendment layering without modifying the shared submodule.
- Refreshed manifest examples and validation fixtures to `v0.5.2`.

## [0.5.1] - 2026-04-06

### Added
- Portable RTK wrapper template: `templates/RTK_LOCAL_WRAPPER_TEMPLATE.sh`.

### Changed
- Updated RTK adoption and submodule consumer runbooks to recommend repo-local tracking through `scripts/rtk-local.sh` with `RTK_DB_PATH` pointing at `./.rtk/history.db`.
- Updated repo-local RTK instruction templates and release guidance to support portable wrapper-based evidence capture.
- Refreshed manifest examples and validation fixtures to `v0.5.1`.

## [0.5.0] - 2026-04-05

### Added
- Standalone RTK tooling adapter: `adapters/tooling/RTK_CONTEXT_ADAPTER.md`.
- RTK adoption runbook: `runbooks/RTK_ADOPTION_RUNBOOK.md`.
- Repo-local RTK bootstrap templates:
  - `templates/AGENTS_RTK_SNIPPET_TEMPLATE.md`
  - `templates/RTK_INSTRUCTIONS_TEMPLATE.md`

### Changed
- Extended governance manifest contract to support `tooling/rtk`.
- Updated strict Claude/Codex examples and fixtures to require RTK alongside provider adapters.
- Added RTK release evidence requirements to strict Claude/Codex workflows.
- Expanded governance validation to enforce RTK adapter coverage, manifest version alignment, and RTK documentation consistency.
- Updated README, migration, compatibility, release, and submodule runbooks for RTK-enabled consumer rollout.

## [0.4.0] - 2026-03-16

### Added
- Atomic-scope policy guardrails requiring one acceptance target (`SCN-*`) or one chunk SCN prefix per implementation PR/MR.
- Executable chunk-scope validator: `scripts/validate_chunk_scope.sh`.
- Branch protection baseline now includes required `chunk-scope` check.
- Submodule consumer runbook guidance for fork-first upstream sync and backport workflow.

### Changed
- Planning methodology chunk-readiness gate now requires declared atomic PR scope target.
- Governance consistency rules and validator script now enforce chunk-scope policy and runbook requirements.

## [0.3.0] - 2026-03-14

### Added
- Core autonomous delivery policy: `core/AUTONOMOUS_DELIVERY_GOVERNANCE.md`.
- Autonomous delivery runbook: `runbooks/AUTONOMOUS_DELIVERY_OPERATIONS.md`.
- Expert-agent board selection process and scoring rubric in board governance policy.
- New schema contracts:
  - `contracts/board-member-profile.schema.json`
  - `contracts/board-composition.schema.json`
  - `contracts/board-finding.schema.json`
  - `contracts/board-decision.schema.json`
  - `contracts/implementation-handoff.schema.json`
- New board selection templates:
  - `templates/BOARD_SELECTION_DOSSIER_TEMPLATE.md`
  - `templates/BOARD_MEMBER_PROFILE_TEMPLATE.md`
  - `templates/BOARD_COMPOSITION_APPROVAL_TEMPLATE.md`

### Changed
- Extended governance manifest contract with `automation`, `boardReview.selection`, and `boardReview.composition`.
- Upgraded board templates to include machine-readable sections.
- Integrated risk-tier autonomy and board selection requirements into planning, TDR, evidence, strict baseline, and release procedures.
- Expanded validator and fixture manifests for autonomous + board-selection controls.

## [0.2.0] - 2026-03-14

### Added
- Core board review governance policy: `core/BOARD_REVIEW_GOVERNANCE_METHODOLOGY.md`.
- Board review operations runbook: `runbooks/BOARD_REVIEW_OPERATIONS.md`.
- Board packet and opportunity register templates.
- Manifest contract support for board review configuration (`boardReview`).

### Changed
- Integrated board-review outcomes into planning, TDR, evidence, strict baseline, and release procedures.
- Added release gate check for unresolved critical board findings.
- Expanded governance validation script to enforce board governance artifacts and manifest keys.

## [0.1.0] - 2026-03-11

### Added
- Standalone governance repository structure (`core`, `adapters`, `contracts`, `runbooks`, `validation`, `scripts`).
- Normalized planning ambiguity scoring and calibration guidance.
- Core exception/waiver protocol with expiry and accountable approvers.
- Security controls for AI-assisted development workflows.
- Governance manifest schema and example.
- Required evidence contract and validation script.
- Submodule consumer and release runbooks.

### Changed
- Reconciled cross-document contradictions between planning, TDR, and Git strategy.
- Replaced main-only CI statement with pre-merge protection requirements.
- Replaced no-hotfix policy with controlled hotfix policy plus mandatory backfill.
