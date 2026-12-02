A possible scoped follow-up to the enforced-handoff work here, building on the independent-verifier approach already discussed:

At [current main d7679011](https://github.com/ruvnet/ruflo/blob/d76790119134fe82d847e0ebced8fa16389cdbd7/v3/%40claude-flow/swarm/src/unified-coordinator.ts#L930-L960), `UnifiedSwarmCoordinator.handleTaskComplete()` moves a worker-reported result directly to `completed` and emits `task.completed`. For tasks that need independent acceptance, could we reuse the verifier identity and epoch/artifact-hash fencing pattern from #3296 and #3298 at this ordinary swarm boundary, without requiring the federation transport?

An opt-in flow could separate result submission from acceptance: an independently authorized verifier checks the actual artifact against the original task criteria; only a valid PASS for the current attempt emits the terminal completion event. FAIL/UNKNOWN would hold acceptance and return the task for bounded correction or escalation, with a new verification after rework. Late or duplicate results, cancellation and revoked verifier access should not bypass the gate; tasks without verification enabled should retain the existing behavior.

The event-driven completion tests look like a useful starting point for checking that dependent work is not released prematurely and worker capacity is released exactly once. This would complement the CI attestation proposal in #2916, not replace it.

Does this fit the remaining ordinary-swarm handoff work in #640, or is there already a supported integration path that I should look at? This is a source-based design question, not a reproduced bug or a tested patch.
