# Business-Flow Code Walkthroughs

Use when the user wants to understand a feature by following its source code, especially a line-by-line implementation document. The audience is the developer reading the explanation alongside the source. The goal is to let them reconstruct the execution chain without jumping among unrelated declarations or files.

This reference is loaded on demand from the parent `SKILL.md`; it is not a separately invoked skill. Apply this format to the requested explanation, not to unrelated reviews, investigation reports, or implementation work.

## Establish The Scope

- Identify the feature and the comparison baseline from the conversation and source history before labeling lines. If the baseline cannot be established, clarify the uncertain classification rather than inventing which code is new.
- Explain the feature's added or changed business code.
- Include unchanged code only when needed to connect the feature's entry point, data, or execution path. Do not retell existing application construction or framework initialization unless the feature changes that part.
- Read the actual callers, callees, structures, and relevant branches. Keep source snippets and any file/line references consistent with the current source.

## Follow Actual Execution

- Plan the document as business steps: what initiates the flow, which data it prepares, who handles it next, and how the path finishes. Do not organize primarily by filename, class declaration order, or a dump of all workspace members.
- Introduce a structure immediately before the first step that needs it. Explain the members used by that step; unfold other groups when their turn arrives in the flow.
- For every interface/function or structure, explain before showing its code:
  1. **Purpose:** what it does for the business flow.
  2. **Position:** which step it belongs to, who triggers or calls it, and what precedes it. For a structure, identify the step/interface it supports and who fills it.
  3. **Dependencies:** the concrete members it reads or writes, their owner when relevant, and how those members support the action.
- Follow that preamble immediately with the relevant annotated code. After the snippet, state what data or state is now ready and which call/event continues the chain.
- If one function handles multiple phases, explain only the branch relevant to the current step and return to its other branches at their actual business positions. Briefly identify reused helpers rather than forcing the reader to reread whole functions.
- At an asynchronous boundary, connect the producer, result storage, actual wake-up/queue operation, execution context, and consumer. Distinguish scheduling a handler from running it, and performing an operation from handling its completion. Explain reused notification paths from the actual calls, not from their names.

## Annotate Meaningful Lines

- Put the explanatory comment directly above each meaningful code line. Do not add repetitive comments for braces, blank lines, or existing comments.
- Use Chinese headings and explanations for Chinese requests. Use these markers consistently, with the comparison baseline stated once:
  - `【新增】`: added for the feature.
  - `【修改】`: existing code changed to connect or implement the feature.
  - `【已有】`: unchanged code retained only as necessary context.
- For each `【修改】` annotation, state the original behavior, field, or constraint under the stated baseline, then state what it is now. A nearby before-and-after note can cover a tightly coupled block when it keeps the annotation readable.
- For each `【新增】` annotation, explain why the new code is needed at that point in the business flow. Name the behavior or dependency it enables and what requires it.
- Explain the line's concrete effect: which value is read/written, why this check matters, what ownership changes, or what becomes eligible next. Avoid merely restating syntax such as "assign true".
- Preserve real identifiers and code behavior. Clearly mark omissions; do not present invented glue or pseudocode as current source. Add these comments to the explanation's snippets, not the production files, unless source edits are explicitly requested.
- Keep explanations near the lines they explain. A source link or cross-reference supplements the local explanation; it does not replace the context needed to understand the current step.

## Write Long Markdown Incrementally

- Plan a short execution-flow outline, then write the introduction and first complete sections promptly. Do not compose the entire long document or one large write command before saving any content.
- Use separate, sequential tool calls to add small groups of complete sections to the same requested Markdown file. Normally write one to three sections, or roughly 100–200 lines, per call; use smaller chunks when annotations are dense. Keep code fences and their explanations together.
- Continue from the saved content rather than regenerating earlier sections. Keep one final document; chunking is a writing method, not a reason to deliver separate part files or reduce explanation depth.
- After each write, check that it succeeded before continuing. If the turn or connection is interrupted, read the existing document and its tail first, identify the last completed section, and resume without duplicating or overwriting completed work.
- Keep progress updates brief and meaningful between chunks. Saving chunks does not make an unfinished document complete: before delivery, check the full execution chain, heading order, code fences, source snippets and links, and remove any unfinished placeholders.

## Output Boundary

Keep the deliverable focused on assembling the business execution chain. Exclude test cases, testing methods, validation/build instructions or results, delivery inventories, investigation diaries, and appendices. Perform any necessary verification as part of the work without appending those artifacts to this document.

Explain a guard or failure branch beside its business code when it is part of the requested flow. Do not expand that into a separate risk checklist or generic framework tutorial. Include a compact flow outline or sequence diagram only when it helps connect the actual calls and events; do not substitute a diagram for the per-interface preamble and annotated code.

Before delivery, check that the reader can follow each handoff, locate each used member, distinguish added/changed/existing code, and identify the next step without reconstructing the chain from scattered sections. A request for explanation does not authorize code changes, builds, or flashing.
