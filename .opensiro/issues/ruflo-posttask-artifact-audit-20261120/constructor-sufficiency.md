# Ruflo — source-native S3* construction contract

**Canonical storage:** opensiro-contributions/ruflo@opensiro/meta, ruflo-posttask-artifact-audit-20261120.
**Level 1 / Human decision Issue:** [issue.md](issue.md).
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Stage:** PLAN_ONLY / HYPOTHESIS. **DRAFT — NOT PUBLISHED**; NOT_RUN.

## 1. Function-specific construction boundary and methodology checks

**Source and mode boundary:** [d7679011](https://github.com/ruvnet/ruflo/commit/d76790119134fe82d847e0ebced8fa16389cdbd7), ordinary standalone swarm, not federation fixtures, managed learning or maintainer CI.
**Target transition:** S3*=— -> S3*=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 produces work; S2 consumes completion; S3 manages commitments; S3* distinct verdict; S4 learning and S5 authority outside proposal.
**Function witness:** Separate artifact judgment affects acceptance/rework/escalation; corrected attempt re-observed.
**Counterfactual owner test:** Without independent verdict owner, enforcement alone cannot assess artifact against original goal.
**Possible methodological negative control:** Inline deterministic check may suffice without distinct S3* ownership.
**Contributor / maintainer priorities:** #640 broad programme, no consent for this seam.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B

**Original native workflow:** [handleTaskComplete](https://github.com/ruvnet/ruflo/blob/d76790119134fe82d847e0ebced8fa16389cdbd7/v3/%40claude-flow/swarm/src/unified-coordinator.ts#L930-L960) settles, emits task.completed, releases domain agent.
**Closest existing solution:** #3296 federation verifier keys, submitted -> completed or rejected/requeued fenced by epoch and artifact hash; #3298 independent validators. Managed host checks are not a sandbox.
**Relevant original Issues/PRs:** [#640](https://github.com/ruvnet/ruflo/issues/640) umbrella; [#2916](https://github.com/ruvnet/ruflo/issues/2916) CI; [#3296 head](https://github.com/ruvnet/ruflo/tree/1303a91b5cc0eec9fb5f45ff8e6ce2f2cc18d3e8), [#3298 head](https://github.com/ruvnet/ruflo/tree/50b61e7e723e1fbd775c65b9f7828e1450e01e9e) OPEN_PR; [#4471](https://github.com/ruvnet/ruflo/pull/4471) MERGED; [#4477](https://github.com/ruvnet/ruflo/pull/4477) OPEN_PR follow-up; #3967 merged and #3683 closed unmerged lifecycle fixes.
| Required C link | Track A | Track B | Falsifier |
| --- | --- | --- | --- |
| Independent judgment | Federation verify; managed host-owned checks | Ordinary task artifact/attempt binding and independent verdict | Equivalent shipped path or producer controls verifier |
| Corrective closure | Coordinator events and retry; federation epoch/hash | Pending verdict, hold/rework/re-audit | Premature completion or no return |

**On-top distinctness:** Reuse #640; concrete ordinary integration, not new federation transport.
**Source ambiguity / rights blockers:** Future independent identity, artifact and lifecycle validation needed; no metadata rights blocker.

## 3. Minimal complete S3* first-party C construction

**Required property:** Developer composes independent authorized autonomous verdict owner that can reject and reobserve selected results.
| Component | Existing | Proposed | Legitimate owner/effect |
| --- | --- | --- | --- |
| Ordinary completion | handleTaskComplete, waitForTaskCompletion | Separate submitted result from terminal settlement | Coordinator enforces verdict, rework |
| Verifier | Federation verify, managed checks | Attempt/artifact fence, independent PASS/FAIL/UNKNOWN | Authorized independent actor; corrected artifact checked |

**Architectural C-sufficiency argument:** Reuse native verifier pattern without requiring Nostr/SQLite; alternatively use verified federation mode if suitable. No logging or signed worker claim is sufficient. Isolate credentials from untrusted worker code; release capacity exactly once without releasing dependents early.
**Explicit non-goals:** No policy authority, generic supervisor, CI replacement or other function upgrade.
**Implementation dependency graph:** P1 identity/evidence/lifecycle -> P0 opt-in integration -> native tests.

## 4. Priorities, optional alternative and stopping rules

**P0 and P1:** As in receipt; inspect event/assignment/timeout before terminal settlement changes.
**P2:** NONE.
**Alternative path:** Inline tests or supported verified mode where suitable.
**Stop:** Equivalent ordinary path or infeasible lawful authority/evidence/lifecycle binding.

## 5. Future source-native acceptance — derive tests, do not copy a matrix

**Native test commands and entry points:** [swarm package](https://github.com/ruvnet/ruflo/blob/d76790119134fe82d847e0ebced8fa16389cdbd7/v3/%40claude-flow/swarm/package.json) test script vitest run; unified-coordinator-event-driven-wait.test.ts, coordinator.cancellation.test.ts. NOT_RUN.
**Positive functional closure:** Valid PASS emits task.completed once; FAIL holds and triggers authorized correction and re-audit.
**Independent alternative (where applicable):** Distinct verdict on identical worker report changes whether dependent task proceeds.
**Negative authority and compatibility (where applicable):** Absent/revoked verifier, stale attempt/artifact, late duplicate, timeout and cancel never auto-pass; default unchanged.
**Matched native alternative:** Inline tests or supported federation under same task/model/budget.
| Proposed test | Setup | Expected return | Falsifier |
| --- | --- | --- | --- |
| Selected task | Extend event-driven wait test | Terminal event after PASS | Early event |
| False completion | Independent failed fixture then correction | FAIL -> rework -> new verdict | Worker claim overrides |
| Races/default | Cancellation/assignment tests | No stale acceptance; capacity once | Duplicate settlement |

## 6. Proposal verdict, falsification, evidence ownership and handoff

**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Equivalent shipped ordinary path or impossible independent evidence/decision and corrective return.
**Validation state:** NOT_RUN
**Ownership of truth:** Profile semantics, Skills methodology, Index historical grade, original implementation/adoption, roadmap.md case decision.
**Cost status:** NOT_MEASURED
**Next permitted action:** Separate exact approval for additive comment in #640; no implementation.
**Human backlink:** [issue.md](issue.md).
**case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** Prepared with AI assistance; no tests or independent human review presumed.
