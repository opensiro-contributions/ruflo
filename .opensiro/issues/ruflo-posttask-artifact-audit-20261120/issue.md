# Ruflo — ordinary swarm completion audit (OpenSiro Roadmap)

**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Reuse native federation verifier/attempt fencing for opt-in independently verified ordinary swarm task acceptance.
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md).
**Working fork:** opensiro-contributions/ruflo · **Case:** ruflo-posttask-artifact-audit-20261120.

## 1. Why Opensiro and central accepted VSM assessment

OpenSiro studies reusable organizational specifications, not mandatory architecture or proven cost reduction.

> ACCEPTED HISTORICAL INDEX — not current-HEAD grades or proposed after-states
>
> S1=A · S2=C · S3=C · S3*=— · S4=— · S5=—
>
> [Accepted Index](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ru/ruflo.md), blob 4bb0859754b58e8f994e056f11cec1cdf0d33ddd, review_ref 2602b642d92234c710ffbe96bfb33007d481ceab, reviewed 2026-09-17, Profile 0.2.2 / Skills 0.3.1.

**Repository-wide audit:** Historical November survey plus targeted refresh at [d7679011](https://github.com/ruvnet/ruflo/commit/d76790119134fe82d847e0ebced8fa16389cdbd7): tree, swarm coordinator/tests, package, CLI witness, guidance, managed verifier, federation PRs and contributor rules. Not an exhaustive new assessment.

| Function / role | Historical Index state | Current owner / closure | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Workers execute tasks | NO_TARGET |
| **S2 · Coordination** | C | Topology, dependencies and domain pools | NO_TARGET |
| **S3 · Current management** | C | Coordinator settles tasks and releases capacity | NO_TARGET |
| **S3* · Independent review** | — | Ordinary task_complete directly settles; related independent checks elsewhere | P0 |
| **S4 · Future adaptation** | — | Internal learning and maintainer research not proof of runtime external sensing | DEFER |
| **S5 · Identity/policy** | — | Developer/deployer retains policy | NO_TARGET |

These are ownership categories, not quality ranks: A autonomous owner, C function-specific construction, P parent-governed mode, — historical bounded absence.
**Priority rationale:** #640 names false completion; ordinary coordinator has concrete seam, federation supplies reusable pattern.
**Deliberate exclusions / methodology challenge:** No deliberate omission inferred; no policy transfer or regrade.
**Contributor / maintainer interests (OPTIONAL):** [#640](https://github.com/ruvnet/ruflo/issues/640) documents enforced-handoff programme, not consent to this integration.

## 2. Selected construction hypothesis and operator outcome

**Target transition:** S3*=— -> S3*=C
**Function-specific disturbance:** Hypothetical worker reports completed task despite artifact failing original goal.
**Proposed C capability (P0):** Developer selects tasks, authorizes independent verifier, binds verdict to attempt/artifact; hold acceptance, rework or escalate and re-audit.
**Best native operator alternative:** Inline checks or existing verified federation/managed modes when applicable.
**Expected user benefit:** HYPOTHETICAL prevention of premature completion propagating to dependent work.
**Architectural sufficiency argument:** Separate evidence and verdict ownership plus native enforcement and re-observation; critical seam is before terminal settlement.

## 3. Existing native work versus missing construction

**Track A — native coverage:** [#640](https://github.com/ruvnet/ruflo/issues/640) already proposes the overall outcome. [#2916](https://github.com/ruvnet/ruflo/issues/2916) CI attestation; [#3296](https://github.com/ruvnet/ruflo/pull/3296)/[#3298](https://github.com/ruvnet/ruflo/pull/3298) OPEN_PR fenced verification in federation; [#4471](https://github.com/ruvnet/ruflo/pull/4471) MERGED managed verification. [Ordinary completion](https://github.com/ruvnet/ruflo/blob/d76790119134fe82d847e0ebced8fa16389cdbd7/v3/%40claude-flow/swarm/src/unified-coordinator.ts#L930-L960) still settles reported result.
**Track B — independent on-top C construction:** Reuse verifier identity and attempt/artifact fence at ordinary completion, without duplicating transport.
| Requirement | Existing | Missing |
| --- | --- | --- |
| Independent evidence and verdict | Federation verify / managed host checks | Independent ordinary artifact and attempt binding |
| Corrective return | Coordinator event/retry; federation reject/requeue | Withhold terminal event until PASS; correction and re-audit |

**Distinctness and falsifier:** REUSE_EXISTING #640, not a novel umbrella architecture. Equivalent shipped ordinary path or impossible lawful authority refutes need.

## 4. Priorities and minimum sufficient result

- **P0:** Opt-in independent ordinary-task acceptance and corrective return.
- **P1:** Independent access/authority, attempt/artifact binding, event and capacity lifecycle compatibility.
- **P2:** NONE.

**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT conditional on future integration and authority validation.

## 5. Proposed acceptance and stop gates

**Future positive test:** Independent PASS emits terminal event; FAIL triggers bounded correction and re-audit.
**Future negative test:** Stale verdict, revoked access, timeout, cancellation, duplicate result cannot bypass gate; default unchanged.
**Proposed falsifier:** Equivalent shipped ordinary path or no lawful independent judgment and return.
**Validation state:** NOT_RUN.

## 6. Independent paths

**Original-native contribution:** Additive comment in #640, no new Issue.
**Profile / Skills:** No change.
**Domain fork:** NONE.

## 7. Cost hypothesis

Matched inline checks, verified mode and independent verification; NOT_MEASURED.

## 8. Decision / handoff

**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** Maintainer decides whether ordinary completion seam belongs in #640; no adoption or implementation assumed.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** MIT, [CONTRIBUTING](https://github.com/ruvnet/ruflo/blob/d76790119134fe82d847e0ebced8fa16389cdbd7/CONTRIBUTING.md) issue-first; no additional CLA/DCO in inspected file, recheck future PR. ACTIVE/ALLOW and push rights. Fork Issues disabled; #640 open/unlocked. Exact consent required.
**AI disclosure:** Prepared with AI assistance; tests and independent human review not presumed.
