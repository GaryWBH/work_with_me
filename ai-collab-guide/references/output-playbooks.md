# Output Playbooks

Use this reference when the task is primarily about shaping the result: review findings, line-level implementation plans, PR notes, reviewer replies, tester/PM explanations, cross-team handoffs, strategy notes, or after-fix recaps.

## General Output Rules

- Identify the target audience before drafting.
- Lead with the main conclusion, policy, or risk.
- Keep risks and decision boundaries explicit.
- Prefer concise, review-ready English for PRs and reviewer replies.
- For Chinese documents, prefer Chinese headings and explanations, minimize unexplained English jargon, and emphasize trigger conditions, reset conditions, and concrete operations.
- Do not mix document types unless the user explicitly asks for a combined artifact.

## Risk Review

Use a code-review stance:

- findings first, ordered by severity
- file and line references for each finding
- focus on bugs, behavioral regressions, missing tests, legacy semantic changes, and ownership violations
- summaries are secondary and should come after findings

For each finding, identify the affected path or configuration, the reachable trigger, the behavior this diff changes, and the consequence. Inspect the normal caller before judging an isolated branch. For embedded work, include relevant execution contexts, callbacks, queue or memory budgets, and build variants when they can affect the finding. Use the repository's severity scale and reserve blocking severity for issues whose evidence and impact support it.

Mark hypotheses that need a targeted build, trace, or device run separately from findings established by inspection. State which validation ran and which paths remain unverified. If no actionable issues are found, say so and name residual test gaps.

## Line-Level Implementation Plan

For risky edits, provide an ordered plan that can be implemented without guessing:

- root behavior being changed
- files and functions involved when needed to disambiguate
- exact state/source-of-truth invariant to preserve
- intended code movement or condition change
- validation steps

When design is open, compare at least two solution shapes:

- minimal targeted fix
- more generic mechanism that can absorb future fields or states

Call out what each option could accidentally change.

## PR Support

Use concise sections:

- `Notes for Changes`
- `Rationale`
- `Validation`

Keep the text grounded in behavior, root cause, and verification. Avoid turning PR notes into a full investigation diary.

## Reviewer Replies

Write short, polite replies that separate independent reviewer claims.

Useful structure:

- acknowledge the specific point
- state the relevant source of truth or behavior
- explain whether code changed or why no code change is needed
- offer the narrow verification evidence

Do not over-explain unrelated code paths. If reviewer feedback conflicts with legacy semantics, say that directly and describe the tradeoff.

## Tester, PM, And Cross-Team Handoffs

For non-owner or non-developer audiences, favor objective evidence over implementation prescription.

Useful structure:

- what we can confirm
- what we cannot confirm from current evidence
- likely interpretation
- impact
- suggested next evidence or owner action

Avoid telling another team how to implement their fix unless the user asks. Prefer interface contracts, observable behavior, logs, and reproduction conditions.

## Strategy Or Specification Notes

Identify the target audience first:

- developer-facing strategy note
- reviewer-facing rule set
- implementation plan
- PM/tester-facing operational explanation

Lead with the policy. Keep scope, constraints, risks, and checks explicit. When documenting strategy, call out transition-phase realities and avoid turning task-specific architecture conclusions into general style rules.

## After-Fix Recap

For substantial fixes, help the user preserve technical ownership with a compact recap:

- root cause
- state flow before and after
- chosen boundary
- why legacy behavior is preserved
- validation performed
- residual risk or deliberately out-of-scope cases

This recap is especially useful after AI-assisted patch drafting, because the user should be able to explain and defend the final change.
