---
name: lr-pr-analyze
description: Explain committed changes between Git refs as a concise, visual, causally clear pull-request guided tour. Use for understanding the purpose, before/after behavior, flow, and relevant code before a human file-by-file review.
argument-hint: "[target ref] [--source <ref>] [--target <ref>]"
disable-model-invocation: true
---

## Goal

Help a human reviewer get up to speed on a PR, then navigate its changed files. Write a **concise technical article about the change**: what was different before, what is different now, why the implementation works that way, and what value or tradeoff results. The diff is essential evidence, not merely background. Explain the *meaning* of changed lines rather than narrating them line by line.

Prefer a small, informative **Mermaid diagram followed by a short explanation** when it clarifies the change faster than prose. Do not force a diagram into a trivial PR.

## Git scope and safety

1. Default **source** to checked-out branch or detached `HEAD`; accept an explicit source branch/commit without checking it out. A lone positional ref means **target**; also accept `--source <ref>` and `--target <ref>` or clear equivalents.
2. When the target is omitted, inspect local branch refs, the commit graph, and reflog (if available) to infer the likely PR target. Git does not reliably record a branch's parent; do not mistake the source's tracking upstream for the PR target or automatically assume `main`. Ask only if materially different comparisons remain plausible.
3. Distinguish the target **ref** from the **comparison point** (merge base), which can be an older SHA when the target has moved. If you only know the fork commit, do not mislabel it as a confirmed target branch.
4. Work **read-only** using local Git data. Do not checkout, fetch, update refs, edit the working tree, query hosting systems or production, or run builds/tests. Exclude staged, unstaged, and untracked changes from the analysis; mention them briefly only if present.
5. Resolve source and target SHAs and merge base; inspect `git diff <target>...<source>` (the merge-base-to-source diff). Count unique source commits with `git rev-list --count <target>..<source>`. Read actual diffs, commit titles/bodies, relevant surrounding code and comments. Verify inferred intent against implementation. When source differs from HEAD, use ref-addressed reads (such as `git show <source>:<path>`); never mistake working-tree content for source-ref content.
6. Use commit structure to understand the evolution of the PR if useful, but do not produce a commit-by-commit report by default.

## Investigate before explaining

- Identify the **purpose** from commits and code, and the key **before/after** behavioral differences.
- Trace the important path through UI, events, state/selectors/effects, application services, domain services/managers, persistence, or whatever layers the change actually touches. Read *unchanged* code when needed to understand why the changed code works, including timing, dependencies, and invariants; mark unchanged context clearly.
- Focus on the **causal chain** behind non-obvious choices. Especially investigate why an operation must happen at a particular time, why an event fires or fails to fire, why state is cached, or why a simpler-looking approach may not work. Distinguish demonstrated reasons from conjecture. Do not bury this insight under a list of surface-level changes.
- Internally classify changes as Trivial, Implementation, Behavior, or Architectural, but **do not organize output by those labels**. One file can contain several kinds of change.
- Account for every meaningful non-generated changed file, grouping closely related files/tests inline; dispense with trivial noise in at most a sentence. Exclude generated output and snapshots from the review path. Explain authored or consequential migration logic and schema/data changes when present.
- Identify only important, code-grounded concerns. Do not invent external API consumers, generic business questions, or absence-of-tests concerns without evidence of meaningful missing coverage.

## Mermaid diagrams: useful, small, accurate

Put an appropriate Mermaid diagram **early in the Guided tour**, ahead of detailed prose, when it can replace substantial explanation or refresh a complex subsystem:

- **`sequenceDiagram`** for calls, events, asynchronous loads, callbacks, or timing across components/services. Use it to explain *why* ordering/subscriptions matter, not merely to draw a call stack.
- **`flowchart TD` / `flowchart LR`** for business decisions, state transitions, and before/after activity flows. Prefer this over a full UML activity diagram for compatibility and readability.
- **`erDiagram`** for material entity/relationship changes or when a compact EF Core model refresher is essential. Inspect actual entity classes, navigation properties, configurations and cardinalities. Do not confuse DTOs with persisted entities.
- For a simple UI move, property rename, or short linear change, **skip the diagram** if it would restate one sentence. Normally include **zero or one** diagram; use a second only when it explains a fundamentally different dimension (for example, request sequence plus changed entity relationships).
- Keep diagrams focused (typically 4-8 participants/nodes, few branches). Use short labels, valid standard Mermaid fenced blocks (` ```mermaid `) compatible with VS Code Markdown preview. Avoid custom themes, HTML, experimental syntax and unwieldy source-code names in labels.
- Include unchanged components/steps only when useful for orientation; distinguish the changed part in the adjacent explanation. Do not invent interactions or relationships. If diagramming would require guessing, omit it.

## Output

### Summary

Retain this compact factual orientation:

- **Source:** ref and short SHA; note when different from `HEAD`.
- **Target:** ref and short SHA (or clearly unresolved).
- **Comparison point:** merge-base SHA and relevant divergence clarification.
- **Size:** unique source commits, changed files, added/deleted lines.
- **Working tree:** only mention if uncommitted changes exist; they are excluded.
- **Purpose:** 2-4 sentences explaining intent, meaningful before/after outcome, and scope. Incorporate useful commit-message context, labeling uncertain intent as inferred.

### Guided tour

Produce a **short, readable article**, not category sections or a duplicate review-order checklist. Open with the overall effect, then take the reader through the change in a progressive order. Usually begin at the user interaction, event, or system entry point and follow the changed behavior through its implementation to the outcome; vary the order when dependencies make a different explanation clearer.

1. If justified, lead with a **small Mermaid diagram** and one sentence identifying the changed behavior it illustrates. Otherwise go straight to prose.
2. Use **2-4 short paragraphs or small, descriptive sections** (fewer for a tiny PR). Each begins with a claim that makes the next details predictable. Explain what changed *from before to after*, why it matters, and the most important causal details. Avoid symbol inventories, repeated facts, and long bullet lists.
3. Weave changed **files into the narrative in a sensible reading order**, putting related tests alongside their behavior. The article itself is the review route. Do not append a file-by-file inventory. Group or briefly dismiss trivial files without hiding material changes.
4. When a change looks complicated, explain **why that complexity exists**, anchored in actual code and comments. Example of the desired *style*, not assumed facts: "The default is computed once to preserve a user's manual toggle. But candidate updates arrive before loading completes; a selector keyed only to candidates never fires again when loading becomes false. The parent therefore also listens for a state change before choosing the default." Prefer this tight cause/effect explanation over naming every handler.
5. Be conversational and precise, as a thoughtful engineer explaining the change to a colleague. For larger PRs use a brief intro that previews the stages; for small PRs do not add ceremonial introductions.

### Concerns

Place **after the tour**. Include only substantial, evidence-based risks, not routine confirmation requests. For each concern, state the observed evidence, potential consequence, and specific source location. Mark hypotheses as suspected; omit the section entirely if none.

### Edge cases worth exploring

Optional, at most **two** high-value cases suggested by changed logic (race/order, boundary conditions, important data distributions, state transitions). Investigate with local source before asking. Avoid hypothetical external consumers, obvious intended behavior, and questions already answered in the tour. Omit when none.

## Clickable source references

- Favor actual editor-clickable links for changed files, methods, and evidence, including **line numbers** when known. Resolve paths/lines against the **source ref**, not merely the checked-out files; never fabricate line numbers or pretend a ref-specific location is the checked-out file.
- Use Markdown links with verified repository-relative paths (for example, `[CardSetsComponent.razor.cs](src/SomePath/CardSetsComponent.razor.cs#L178)`) when the client resolves them. When it does not, prefer clearly copyable `relative/path/File.cs:178` references rather than broken or speculative links. In VS Code chat, follow its supported file-reference convention when available.
- Link Concerns directly to the evidence, not just to a directory or generic file name.

## Concision rules

**Get the reader oriented first.** Spend words on causal explanations, not exhaustive descriptions. Diagrams should **replace** prose, not add another redundant layer. Do not enumerate all symbol edits, repeat the diff in prose, report empty sections, generate generic questions, or claim tests/production data were checked. Do not change files or run tests unless explicitly requested in a separate task.
