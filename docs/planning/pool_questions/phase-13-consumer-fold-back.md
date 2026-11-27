---
phase: 13
stage_produced: plan
---

# Phase 13 Pool: Consumer Fold-Back (gate practice proven in a consumer)

## Goal

Fold practice that a consumer has proven on real hardware back into ADG
core as backward-compatible minors, one minor per practice. The consumer
is Hephaestus, an autonomous delivery foundry running an embedded proving
ground.

Each practice is about how a frozen gate decides PASS, FAIL or escalate
for work an AI maker produced. ADG should state the general rule. The
consumer keeps its instance machinery in its own overlay.

Also ship a patch so Astaire stops crashing on binary files under scanned
planning paths. The consumer hit that crash and has been unable to scan
since 2026-11-22.

## Scope

- **Patch v1.3.2:** Astaire v0.6.4 skips binary and non-UTF-8 files in
  collection scans. ADG re-pins Astaire.
- **Five doctrine minors,** each additive with no breaking change:
  1. machine-checkable acceptance predicates with liar and trap
     anti-proxy fixtures;
  2. a simulated pre-check as a measured filter before an irreversible
     action;
  3. maker write-set isolation, plus an adversarial-maker battery;
  4. a schema-pinned failure-feedback bundle and a diagnostic menu for
     the repair loop;
  5. promotion to unattended operation on a measured reliability bar,
     with fail-closed demotion and sticky disagreements, plus an optional
     independent physical-effect observer.

**Out of scope:**
- the consumer's instance machinery: card schemas for a specific chip,
  bar numbers, observer and broker contracts, bench procedures;
- unproven consumer drafts: skills, agent profiles, execution plans,
  delegation, SkillOpt, the loop block, intervention, verdict coherence.

  Those drafts stay parked in the consumer until it brings them back with
  evidence.
- any MAJOR change. A proposal judged breaking stops the minor sequence
  and goes to the accountable human (Q4).

## Resolved Questions

Q1–Q8 were resolved by the accountable human (cms-pm) on 2026-11-27, in
the consumer's D-67 review and its execution follow-ups. The consumer
record is its Phase S Round 6 pool, cited by reference only.

### Q1: Which practices fold back

**Resolution:** the five listed in Scope.
- Each is proven by consumer evidence: a hardware-signed close-out or a
  separate-checker score.
- Practices from the consumer that are not yet proven are excluded until
  they are: a timing-measurement observer and a protocol-level predicate.

### Q2: Packaging

**Resolution:** one MINOR per practice, released in sequence, so stopping
after any one still leaves the earlier minors shipped.

### Q3: Version numbers

**Resolution:** numbers are assigned at release, in Scope order.
- After v1.3.2, the first minor is v1.4.0.
- Version targets written inside any parked consumer draft (v1.3.0–v1.7.0)
  are void. Those numbers predate this phase, and v1.3.x already shipped.
- **Redirect, recorded:** the consumer's review first planned a "v1.2.4"
  patch. On 2026-11-27 it found v1.3.0/v1.3.1 already shipped, and the
  human redirected the patch to v1.3.2 (consumer Round 6, execution note E1).

### Q4: What happens if a minor turns out to be breaking

**Resolution:** the sequence stops (the unified stop rule in the chunk
plan).
- **Trigger:** a breaking-change finding by the author or the checker, at
  the minor's brief or at authoring.
- **Decider:** ADG's accountable human (cms-pm).
- **Effect:** the minor never ships as a minor. A MAJOR becomes a separate
  future phase.
- **Phase close:** Phase 13 may still close, recording the minor as
  stopped.

### Q5: The Astaire binary-file crash

**Resolution:** fix it now as a patch.
- The fix goes in Astaire v0.6.4, made in the standalone Astaire checkout
  (the Phase 12 cross-repo rule).
- ADG v1.3.2 re-pins Astaire and makes no doctrine change.

### Q6: Name-scrub and evidence

**Resolution:**
- Every minor's text passes the consumer's banned-names lint before it is
  authored.
- Consumer evidence is **cited by reference** (repository, path, commit),
  never copied. Device identifiers never enter ADG.

### Q7: Gate per minor

**Resolution:**
- The pool and the fully specified chunks (SCN-13.0, 13.1, 13.7) must reach
  a separate-checker **strict** PASS.
- The five minors are outlines here. **Each needs its own chunk plan at
  strict PASS before its text is authored**, which matches the consumer's
  rule that every approved chunk has a strict-PASS plan.
- Each authored text also needs a strict PASS before its release.
- **The sign-off on this plan is interim.** It authorises SCN-13.0 and 13.1
  only. Phase sign-off (SCN-13.7) requires every minor's chunk plan closed at
  strict, or recorded as stopped.

### Q8: Execution and publishing

**Resolution:**
- This phase plans all five minors.
- Only SCN-13.0 (bootstrap) and SCN-13.1 (v1.3.2) execute now. Authoring
  each minor is a later session.
- Before every push to a public repository:
  - `gitleaks` is clean;
  - a grep for the consumer's bench device identifiers is clean;
  - the name-scrub lint is clean;
  - the accountable human confirms the exact push.

  These are the consumer's per-visibility publishing rules.

## Open Uncertainties (flagged for the accountable human)

- **U-13-1: target documents.** The placements in the chunk plan are
  proposals. Each minor's chunk confirms its target or changes it.
- **U-13-2: risk tier and board.** Minors SCN-13.2–13.6 change core
  doctrine that every consumer reads, so **high** tier is proposed.
  - **What high tier requires.** Per `AUTONOMOUS_DELIVERY_GOVERNANCE.md`'s
    tier table: "automated execution, manual gate", with approvals of
    "chair signoff + reviewer", and a board required.
  - **The precedent.** The sign-off rows for Phases 8.2, 8.3, 9 and 10
    record a board chaired by an expert-informed simulated persona (BM-012),
    with cms-pm as the named human approver.
  - **The constraint.**
    - `BOARD_REVIEW_GOVERNANCE_METHODOLOGY.md` requires human chair approval
      of the board composition.
    - Personas "MUST never be presented as endorsements".
  - **The human's decision:** whether that precedent satisfies high tier
    for these minors, and whether a second human is needed. The decision
    is made before SCN-13.2's chunk plan is scored.
- **U-13-3: new contracts.** SCN-13.5 (the feedback bundle) and SCN-13.6
  (the observer) may each warrant a contract schema. That is decided at
  their chunk.

## Ambiguity

### Score #1, 2026-11-27 (separate checker, summarised; full report kept in the consumer session record)

- **Checker:** claude-opus-5-5, a fresh Claude Code subagent. It did not
  author these artifacts and worked read-only.
- **Hashes scored:**
  - pool: `4ebf1067…f5cc640`;
  - chunk plan: `40de89fe…f0e2d`.
- **Results:**
  - Pool: 0.0272 ambiguity, mean confidence 4.125.
  - Plan: 0.0523, mean confidence 4.00.
  - Combined: **0.0393 ambiguity, mean confidence 4.06. Default PASS,
    strict FAIL.**
- **Findings P13-F1 to F20.**
  - **Severity:** 1 high (SCN-13.4 implied a fourth terminal state), 11
    medium, 6 low and 2 info.
  - **Disposition:**
    - The high finding and every medium finding are addressed in the
      current pool and plan, along with low findings F13–F17.
    - F18 is addressed by citing checker and close-out evidence per minor.
    - F19 is addressed by the ordering note on SCN-13.1.
    - F20 is addressed in the TO-DO and in SCN-13.1-03's normalisation.
  - The Astaire fix additionally gains lossy decoding on sync and context
    (F4).
- **Gate structure (F19 and the checker's route note):**
  - Strict is applied to the pool and to SCN-13.0/13.1/13.7.
  - The minors are outlines. Each gets its own strict-scored chunk plan.

### Score #2, 2026-11-27 (fresh separate checker, summarised)

- **Checker:** claude-opus-5-5, a fresh subagent that was neither the
  author nor checker #1. It worked read-only, at `42d59a2`.
- **Hashes scored:**
  - pool: `ed9df1f7…f022383c`;
  - plan: `d5ae8000…639a800a8c`.
- **Results:**
  - **(A)** Strict scope (the pool plus SCN-13.0/13.1/13.7): 0.0314
    ambiguity, mean confidence 4.25. **Strict FAIL, on confidence only.**
  - **(B)** Outlines (SCN-13.2–13.6), directional: 0.0507 / 4.00. Default
    PASS.
  - **(C)** Combined, for information: 0.0376 / 4.17.
- **F1–F20:** closed or mostly closed. F15 and F18 had residuals, now G1 and
  G9.
- **The split:** legitimate only under three conditions. They are now
  written into the plan as its legitimacy conditions.
- **New findings P13-G1 to G11, addressed after the score:**
  - **G1:** the evidence root moves to `88067f2`.
  - **G2:** the ordering rule now allows local preparation only, with a
    deviation note.
  - **G3:** the board scan loop now applies the filter, with a test. This
    was a real code gap.
  - **G4:** a context test and the CHANGELOG lines.
  - **G5:** the -06 rows, and wider evidence cells.
  - **G6:** the interim sign-off, risk tiers on the outlines, and
    SCN-13.7-03.
  - **G7:** the stop trigger includes a worktree failure.
  - **G8:** the line references, and the pointer amendment step.
  - **G9:** the final L1 PASS citation.
  - **G10:** the tally citation.
  - **G11:** the commit author metadata, which goes to the human as a
    publishing control.

### Score #3, 2026-11-27 (fresh separate checker, summarised)

- **Checker:** claude-opus-5-5, a fresh subagent that was none of the author
  and checkers #1 and #2. It worked read-only, at `0b0c4a9`.
- **Hashes scored:**
  - pool: `73c830ac…f94fa3af0`;
  - plan: `6826426b…cca63e5782748`.
- **Results:**
  - **(A)** Strict scope: **0.0131 ambiguity, mean confidence 4.50. Strict
    PASS,** at the confidence floor.
  - **(B)** Outlines: 0.0569 / 4.00. Default PASS, directional only, and it
    authorises nothing.
- **The legitimacy conditions** are written correctly and carried through
  consistently.
- **G1–G11:** closed or mostly closed.
- **New findings, addressed:**
  - **H1 (medium):** a real code gap. The test-card frontmatter refresh
    caught only `OSError`. It is now fixed, with a fifth regression test.
  - **H2:** the line range is corrected, and the text is quoted.
  - **H3:** the TO-DO is updated.
  - **H4:** the traceability cell is updated.
  - **H5:** U-13-x carries into each sub-pool (legitimacy condition 4).
  - **H6:** `.claude/` and `agent-sessions/` stay out of the Astaire commit.
- **SCN-13.0-06 is met.** SCN-13.1-01 and -02 close on the green-after
  suite run.
