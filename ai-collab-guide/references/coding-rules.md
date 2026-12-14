# Mandatory Code Reduction Rules

Apply these four requirements when implementing, refactoring, debugging, or reviewing code. Use them alongside the [collaboration protocol](collaboration-protocol.md) and the project's specific constraints.

1. **Require a reachable scenario for defensive code.** Before proposing a guard for an unlikely boundary, concurrency issue, or failure, explain how it can occur, the evidence, and the likelihood if known. Obtain Gary's explicit confirmation before adding this speculative protection. Existing protections need their purpose and conditions checked before removal.
2. **Validate external input at the boundary.** Carry validated data internally using types and established invariants. A later check is justified when it protects a distinct necessary condition, such as session ownership that may have changed across an asynchronous boundary.
3. **Introduce abstraction for a present purpose.** Keep straightforward one-use logic near its caller. Extract a helper, wrapper, generic mechanism, or configuration only when it has a concrete current benefit, such as owning a lifecycle or eliminating observed duplication and risk.
4. **Keep control flow simple.** Use the fewest branches, exception handlers, and function boundaries that clearly express the behavior. Preserve local conventions and use a single function where it communicates the flow clearly.

Check the final diff against each rule. Preserve resource ownership, lifecycle guarantees, asynchronous order, and supported legacy behavior. A smaller diff is sound when those guarantees still hold.
