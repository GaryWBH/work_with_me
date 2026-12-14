---
name: firmware-mock-test
description: "Run unattended firmware MOCK tests on a real device, including baseline protection, isolated fixtures, builds, flashing, execution, diagnosis, restoration, and a reviewable report. Use for requests to carry out hardware MOCK testing or prepare its test plan."
---

# Firmware MOCK Test

Complete the authorized test workflow through evidence collection, restoration, and reporting. Derive cases from the current implementation, protocol, and confirmed user decisions.

## Scope and execution

- A request to discuss or review a test plan authorizes planning. For an execution request, establish the permitted source edits, local checkpoints, build, flash, test, and restoration actions from the current task and device. Reuse existing session authorization for the steps it covers. Follow explicit restrictions on commits, builds, or device access.
- Obtain build commands, firmware paths, device parameters, and flashing procedures from the current task, repository, and confirmed session context. Resolve routine details from available evidence. Record the actual settings in the run report.
- For questions and implementation choices within the authorized scope, adopt the recommended option and continue. Record the question, recommendation, rationale, actual choice, and effect. Ask only when an essential condition cannot be established or no viable permitted choice exists.
- Do not modify third-party libraries. Follow project-specific resource and memory requirements.
- Keep fixtures direct and task-specific. Reuse existing test tools where practical. Add reusable helpers only when they remove concrete repeated work.

## 1. Preserve the business baseline

1. Inspect the current branch, tracked changes, and untracked source files. Identify the business source and required configuration to preserve.
2. Record the original branch, revision, and relevant local state. When authorized, use a local checkpoint commit for the business baseline. When commits are out of scope, use the existing revision plus the necessary saved patches and copies of required untracked inputs. Verify that this captures the baseline needed for the test.
3. Prepare an isolated test checkout or test branch from the captured baseline and verify it before fixture edits. Keep the original worktree, unrelated work, and staged changes protected. Store reports, binaries, and raw captures in the run's result directory.
4. Save fixture changes and business fixes separately as authorized local commits or patches. Keep run artifacts and local commits on the machine unless the user authorizes publishing.

## 2. Define coverage and expected results

- Identify the stage under test, normal entry points, outputs, lifecycle, and completion conditions.
- State which upstream systems, consumers, or prerequisites are mocked and which implementation paths run unchanged.
- Choose cases that fit the feature, including normal operation, supported input boundaries, failures, cancellation, cleanup, and repeated operation where relevant.
- Derive assertions from the agreed contract. Record additional assumptions and recommended choices. List exploratory cases separately from required acceptance cases.
- Keep raw execution outcomes and the user's acceptance decision separately. An accepted limitation remains visible in the evidence and report.

## 3. Implement fixtures and observability

- Drive the actual implementation through its normal interfaces or real call paths. Mock external roles and setup conditions without replacing the behavior being verified.
- Add temporary injection, control, snapshot, or notification consumers as needed. Explicitly record forced states, bypassed prerequisites, and their coverage limits.
- Observe actual output values, state transitions, errors, operation counts, and cleanup. Start real dependencies needed by the tested lifecycle so fixture setup failures are identifiable.
- Keep temporary protocol and source changes in the isolated test checkout. Match the project's existing integration conventions.
- Use byte captures or an ASCII hex view when text decoding could distort the observed data. Preserve the original bytes alongside human-readable interpretations.

## 4. Build and flash

1. Run the confirmed build command and retain the full log. Check its exit status and error output, especially when a wrapper script can return success after a failed build.
2. Confirm the firmware artifact corresponds to the intended source and configuration. Record its path, size, hash, build command, source revision, and relevant uncommitted patch.
3. Identify the connected device and verify the build configuration matches it. Serialize access to the same device connection.
4. Follow the confirmed upgrade-mode and flashing procedure. Wait for the device to become available after mode changes.
5. If a tool version requires an equivalent command form, preserve the operation, device, artifact, and flashing region. Record the original failure and adopted command.
6. Confirm application startup and the test entry point before running business assertions. Archive the tested image and relevant layout evidence before another build overwrites them.

## 5. Execute, diagnose, and continue

- Give cases stable IDs and attempts distinct records. Save inputs, expected results, actual observations, assertions, command output, timing, and the firmware identity.
- Classify failures using evidence from the tool, device state, and implementation observations. Distinguish fixture failures, communication interruptions, environment problems, and business failures.
- Use bounded retries for established recoverable problems and record the limits and retry counts. Preserve the first failure. Do not retry business assertion failures until one happens to pass.
- For an interrupted write, inspect whether it took effect before repeating it. Reprepare the entire case when that gives an unambiguous result.
- Fix recoverable fixture, tool, or environment problems within the task scope and rerun affected cases. Handle business fixes according to the current authorization and preserve their separate history.
- Continue until planned cases, permitted recovery, restoration, and reporting finish. When progress genuinely requires user action, report the concrete blocker, attempted recovery, and current source and device state.

## Questions and decisions

Maintain this record throughout the run. Apply recommended choices as they arise, then make the important decisions easy to find in the final response.

| Question or ambiguity | Recommended option and rationale | Adopted choice | Impact and validation | Evidence |
|---|---|---|---|---|

## Failure and retest history

Before changing code in response to a failure, preserve its evidence and source state. Record every failed-test-to-change-to-success sequence so the user can review what made the test pass.

For each failure, retain the case and attempt IDs, exact input, expected and actual output, baseline commit or patch, firmware hash, and original logs. Classify the change as business code, fixture, tool, or environment work.

Record the diagnosed cause, modified files, key diff, and fix commit or saved patch. Link that change to the retest input, source state, firmware hash, observations, and result. A corrected expectation must include its contract basis and decision record.

| Failure ID | Case and attempt | Original source and artifact | Failure evidence | Cause and change type | Fix commit or patch | Retest artifact and result |
|---|---|---|---|---|---|---|

Preserve all attempts when aggregating final case results. A final pass must link to any earlier failure and the change or communication recovery that preceded it.

## 6. Restore and deliver

1. Save fixture code, test commits, scripts, patches, logs, results, and tested firmware in traceable locations.
2. Return to the agreed source and device state. By default, return to the business checkout and restore the intended business firmware when the task authorizes device restoration. Verify source and device state independently, including the preservation of user changes.
3. Confirm the agreed final device state. Use available evidence to confirm temporary test behavior has been removed when restoring business firmware.
4. Report any incomplete restoration or remaining test edits precisely.

Deliver a report containing the baseline and test revisions, device identity, commands and artifact hashes, MOCK boundaries, covered paths, case results, failure evidence, retry history, failure/change/retest records, questions and decisions, exclusions, acceptance decisions, restoration status, and reproduction steps with artifact locations.

End with the overall result, unresolved findings, material autonomous decisions, restoration state, and a link to the report. Keep the report language appropriate to the user.
