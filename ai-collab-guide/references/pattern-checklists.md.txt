# Pattern Checklists

Use this reference when a bug depends on source-of-truth ownership, restore/upgrade behavior, timing, async state machines, event ownership, or ambiguous evidence. Do not load it for simple mechanical edits.

## Anchor Observations To The Interaction Phase

When the same data shape can appear through multiple paths, first identify which interaction phase produced the observation:

- synchronous read / GET response
- subscription initial response
- asynchronous notification / update
- cached value refresh
- background polling or retry

Use the returned payload shape to infer its likely source before expanding the investigation: reset/default value, constructor default, cached value, live calculation, or external source data.

Once a path is proven correct, explicitly exclude it from root-cause candidates. Keep adjacent state-machine risks separate from the direct cause of the current observation. Fix plans must stay bound to the failing phase unless there is evidence that the broader state model is part of the bug.

## Restore, Sync, And Upgrade Source Of Truth

For restore/sync/upgrade bugs, identify who owns each value:

- user-editable setting
- old backup snapshot value
- current firmware / package value
- runtime-only state
- constructor default

Check both read and write paths:

- where the field is written to the backup store
- where the field is read during restore
- whether package files are read anywhere
- whether normal sync and restore use distinct paths
- whether later code overwrites the intended value
- whether missing old data and stale old data require different behavior

Typical invariants:

- Do not overwrite user configuration just to refresh package-defined capabilities.
- Do not silently change legacy restore semantics for unrelated fields.
- The final saved object must come from the intended source of truth, not from constructor defaults by accident.

## Split Restore Semantics When Needed

If one restore whitelist starts to carry two different meanings, split it instead of stretching the old abstraction.

Common split:

- missing-field fallback: values copied only when old restore data does not contain the field
- package-override restore: values copied from current package even when old restore data contains the field

This avoids silently changing older field behavior while still fixing upgrade bugs.

## Review Stale-Value And Skip-Field Proposals

When someone suggests "just skip backup/restore for this field", verify what value remains after skipping:

- old backup value?
- constructor default?
- current package value?
- runtime cache?

If the answer is "constructor default", skipping alone is usually not enough.

## Treat EOF As Its Own Path

In streamed parsing, "next record arrived" and "file ended" are not equivalent.

If the code finalizes an object when the next record type appears, separately check whether the last object still gets finalized on direct EOF.

## Treat Reset And Expiry As First-Class Logic

Do not only ask "what triggers the behavior?" Also ask:

- what prevents repeated execution
- what clears that block
- whether reset depends on a later event, time window, retry, or reboot
- whether skipping an intermediate cycle leaves stale state behind

Many "sometimes it does not trigger" bugs are stale-state or missed-reset bugs.

## Distinguish Candidate State From Final Execution

Many systems do not jump directly from "time matched" to "action happened". Break the path into:

- candidate / eligible state
- additional gating checks
- actual execution
- execution result

This is especially important for notifications, async flows, and hardware-driven state changes.

## Confirm Event Ownership Before Local Fixes

When a component is stuck waiting for an event, do not assume the waiting component is wrong first.

Check, in order:

- who owns the completion event
- whether the producer component supports and sends that event in the deployed version
- whether the event is visible on the transport/log boundary
- whether the consumer callback ran
- whether the proposed fix preserves or changes event ownership

A local fallback that completes the state without the owner event is a semantic change, not a neutral bug fix. Mark that risk explicitly before proposing it.

When comparing fixes, reject options that change ownership or preserve an unverified external-event assumption before ranking by diff size. Only choose the narrowest patch among semantically correct options.

## Compare Success And Failure Traces

When logs or instrumentation are available, compare one success path and one failure path step by step.

Prefer to log:

- current state bits
- gate results
- state transitions
- final execution result

over verbose free-form logs. The goal is to identify the first branch point where the paths diverge.

## Translate Vague Bug Reports Into Evidence Models

When tester, PM, or cross-team reports are ambiguous, first convert the report into an evidence model:

- what is claimed
- what logs, screenshots, traces, or code prove
- what cannot be concluded from the current evidence
- what evidence would decide the next step

Do not build a fix plan on an unverified translation of the issue. If the current evidence only supports a handoff, diagnostic plan, or request for reproduction data, make that the output.

## Testing Guidance

- Prefer focused tests that protect the mechanism being introduced.
- When behavior depends on timing, state, or async follow-up events, compare one successful path and one failing path before concluding root cause.
- Instrument branch points and state transitions, not only final failures.
- Be explicit about whether a test protects entry into an eligible window, later execution, state reset/expiry, or the final external result.
- If fixture-driven behavior tests are fragile or expensive, a count-based or contract-based unit test is acceptable as a first layer.
- Be explicit about what a test protects: whitelist membership count, call path selection, or actual restored field value.
- Do not over-claim test coverage if only the first layer exists.
