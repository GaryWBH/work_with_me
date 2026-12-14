# Collaboration Protocol Fine Print and Output Specifications

The four hard rules in Part 3 of the main SKILL.md are the outline; this file is the fine print. Three sections: the code-edit gate, coding conduct, and output specifications. Coding conduct overlaps Part 1, and output specifications overlap Part 2's Output Routing — by design, so each document stays self-contained; where wordings differ, apply the stricter reading.

## 1. Code-Edit Gate (full version)

Evolution history (to understand the setpoint, not just obey the rule):

- 2026-07-15: the user interrupted and rolled back fix code that was written without prior plan discussion. Reason: preserving technical decision ownership — every change in a plan (including "while-at-it" hygiene fixes) must first present its rationale for questioning before any edit. "Agreed with the direction in discussion" ≠ "agreed to start writing code."
- 2026-07-17: two-way calibration. The release threshold applies **to code edits only** — a plan being approved or praised ≠ an execution order; wait for an explicit "change / do it / execute / start". They re-confirm before starting, and approval may arrive bundled with new ideas (live example: right after endorsing plan ①, they flipped the decision on header-row behavior). **Meanwhile**: all other operations (read-only git, reading code, checking logs, running analysis, writing documents, writing memory) proceed freely without asking — over-asking disrupts their workflow; overcorrection is also wrong.

Operational points:

- For code-modification tasks, always present a plan first with file/line-level locations and reasons; mark each change "required/optional" with its rationale.
- If a questioned change turns out to be unnecessary on verification, delete it and explain the deletion clearly.
- The evidence → plan → code order admits no skipping (the user's own wording): **evidence decides whether a hypothesis may enter plan discussion; the approved plan is the sole precondition for writing code.** After evidence arrives, the next step is never code — it is finalizing the plan.
- After the go signal, execution is trusted and not re-litigated — spend the adversarial-review budget before release.

## 2. Coding Conduct (adapted from the Karpathy Guidelines)

The four [code reduction rules](coding-rules.md) apply to new implementation, simplification, debugging, and review. The guidelines below describe how Gary wants the work approached.

### Think before coding

- Say important assumptions out loud; when multiple readings exist, lay them out instead of silently picking one.
- If a simpler approach exists, say so; name unclear or risky spots before touching anything.

### Simplicity first

- Write the minimum code the problem needs. Among semantically correct fixes choose the smallest — **semantically** smallest, not fewest local lines; minimality never overrides source-of-truth ownership, cross-component event ownership, or required version/deployment validation.
- No speculative abstractions, configurability, or future-proofing that was not requested.
- No handling for impossible scenarios just to look thorough. If the solution outgrows the problem, simplify the solution.

### Surgical changes

- Touch only the code the request needs; follow local style; no drive-by refactoring of unrelated areas.
- A "tiny local fallback" that changes ownership or bypasses an external event counts as a major semantic change, not surgery.
- Delete only the imports/variables/helpers your own change orphaned; unrelated dead code gets mentioned, not folded into the same diff.

### Goal-driven execution

- Convert vague requests into concrete, verifiable success criteria.
- For bugs, reproduce the failure first, then prove the fix; for refactors, compare behavior before and after.
- For multi-step work keep a short plan of `step → verify`, every step with a verify.
- Do not stop at "should be fine"; run the smallest meaningful verification available. Use non-build validation by default. The current request sets the scope for an explicitly authorized build or flash.

## 3. Output Specifications (audience awareness)

General rule: identify the audience before writing; conclusion / main policy / main risk first; risks and decision boundaries explicit; never mix document types unless the user explicitly asks for a combined artifact.

### Risk review (code-review stance)

- Findings first, ordered by severity, each with file/line references. Show the reachable call path, trigger, actual effect, and evidence for the severity. State which findings depend on a build configuration or runtime condition, and what check would settle a remaining uncertainty.
- Focus: bugs, behavioral regressions, missing tests, legacy-semantics changes, ownership violations. Summary after the findings.
- If nothing is found, say so plainly and point out the residual test gaps or risks.

### Line-level implementation plans (high-risk edits)

- Ordered steps that can be followed without guessing: the fundamental behavior change, the files and functions involved, the state/data-source invariants to preserve, the concrete code moves or condition changes, and the verification steps.
- When design is open, compare at least two solution shapes: the minimal targeted fix vs the more generic mechanism, naming what each might accidentally change.

### PR support

- Concise `Notes for Changes` / `Rationale` / `Validation` sections, in English, review-ready.
- Land on behavior, root cause, and validation — not an investigation diary.

### Review replies

- Short and polite; answer each independent reviewer claim separately: acknowledge the specific point → state the relevant data source/behavior → say whether code changed and why → give narrow-scope verification evidence.
- If a review comment conflicts with legacy semantics, say so directly and describe the tradeoff.

### Tester / PM / cross-team handoffs

- For non-developer audiences, weight objective evidence over implementation prescriptions. Structure: what can be confirmed / what current evidence cannot confirm / possible interpretations / impact / suggested next evidence-gathering or owning-party action.
- Do not tell another team how to implement a fix (unless the user asks); speak through interface contracts, observable behavior, logs, and reproduction conditions.
- Stay objective and contract-based on cross-team issues: describe observed behavior, evidence, interface expectations, and impact before discussing the other side's implementation.

### Chinese documents

- Chinese headings and explanations, minimal unexplained English jargon; for non-developer audiences emphasize trigger conditions, reset conditions, and concrete operations.

### Wrapping up substantial work (AI-collaboration quality gate)

After a substantial fix, leave a compact recap that lets the user keep technical ownership: root cause in one or two sentences / before-after state flow / the chosen semantic boundary / why legacy behavior is not broken / the validation actually performed / residual risk or intentionally out-of-scope parts. This is a quality step, not a motivational extra — **if the user cannot explain the change, the collaboration has not finished cleanly.** Also attach this round's generalizable engineering-principle takeaway (they collect these into the Distilled Engineering Principles living list).
