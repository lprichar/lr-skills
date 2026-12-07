---
name: pr15
description: Guide a developer through a committed Git pull-request diff. Deliver a one-minute explanation of purpose and before/after, then a five-minute, visual-first walkthrough of causal flow, data shapes, interfaces, and an efficient file review order. Use when asked to analyze or understand a PR or feature branch.
argument-hint: "[--task <number>] [--source <ref>] [--target <ref>]"
disable-model-invocation: true
---

<!-- pr15 v3.0 | VS Code Copilot user skill -->

# Goal: 1 minute to understand, 5 minutes to grok

Explain **what changed, why, and how to review it**. Write like a good technical journalist: the first few sentences establish the entire story, and each later part answers the question raised by the previous one. Treat the **diff** as essential evidence of change, not merely a list of modified files. Explain the user/system journey, the causal reasons for design choices, and the important before/after differences.

Before drafting, identify the **central thing the reviewer needs to understand**. Then decide which explanation will communicate it with the least effort. This skill is mostly used on nontrivial PRs; do not over-simplify meaningful changes, but avoid encyclopedic reports.

# Git and scope

1. Parse `--task <number>` (optional), `--source <ref>` (default `HEAD`), and `--target <ref>` (optional). A single positional ref means target for compatibility. `--task` is an identifier for the report title; never query an issue tracker to resolve it.
2. Resolve source and target to exact local Git commits. For an omitted target, inspect ancestry, local/remote-tracking refs and available reflog to infer the likely parent; the source's tracked upstream is **not necessarily** the PR target. Prefer a defensible candidate; if ambiguity materially changes results, state it instead of asserting certainty.
3. Record source SHA, target SHA, and `git merge-base <target> <source>` separately. `git diff <target>...<source>` describes the source branch's change since the common ancestor. `git rev-list --count <target>..<source>` counts source-exclusive commits. Do not claim that a target branch has not moved just because a supplied target SHA equals the merge base.
4. Use **only local Git** for ref resolution and committed-change evidence; no GitHub/Azure DevOps queries or fetches. Read commit messages, including their stated purpose, and inspect the diff (`--find-renames` where useful) and both before/after implementations.
5. **PR attribution is committed-only**, not working-tree-only. Exclude staged, unstaged and untracked edits from diff/stats/claims. Read repository files, including unchanged neighbors, for context. If the workspace differs from source SHA or contains local edits, inspect authoritative committed content with `git show <source>:<path>` and `git grep <pattern> <source>`; do not silently mix revisions. Repository source searches are allowed and encouraged for context.
6. Normal analysis is **read-only**: never checkout, create/delete worktrees, fetch, edit, stash, reset, run tests, start the app, query live databases, or inspect secrets. No runtime screenshots or `--include-images` in this version. Use existing selected worktree only for reading. Do not print raw configuration, credentials, environment variables or connection strings.

# Investigation: follow the change from boundary to behavior

- Find entry points and triggers: page initialization/refresh, clicks, incoming request, event, background operation, or migration. Trace which operation happens **so that** the next one can happen. Distinguish sequential prerequisites from independent/asynchronous loads, and identify the real readiness signal. Follow resulting UI behavior and user value.
- Prioritize **changed data shapes**: DTOs, entities, properties, nullability, relationships, request/response payloads, projections, mappings and persistence. Explain each material addition/removal and *why the consumer now needs the data*. Distinguish persisted, computed, and UI-only data.
- Prioritize **interfaces and boundaries**: service contracts, method arguments and return types, validation responsibility, and transformations crossing Page/Component -> AppService -> Service/Manager -> Persistence. Identify other real callers affected by a shared change. Never invent external integrations based solely on an interface being public.
- Check surprising design decisions: caching, event subscriptions, guards, selector reevaluation, data fetching, refactoring and failure paths. Read relevant source comments, surrounding unchanged code and tests to explain **why a simpler path would not work**.
- Examine the actual UI markup or user-visible output before explaining calculated columns or values. Use UI labels and realistic inputs in examples. Use tests to verify rules and boundaries, **not** as a source of arbitrary example rows or as the report's outline.
- Internally classify changes as Trivial, Implementation, Behavior or Architectural. This helps choose priorities; **do not** make those categories compulsory report sections. Cosmetic churn and generated files are noise; still describe significant migrations or data transformations.

# Pick an explanation, not a diagram quota

Formulate one question every visual must answer. Prefer an effective representation rather than forcing a diagram:

- **Business-rule differences** (Add vs Edit, legacy vs new, permission cases): a very small comparison table or clear rule and example. Do not reproduce an exhaustive test truth table when one sentence states the rule.
- **Numerical or validation logic:** one concrete Given/When/Then or before/after using user-visible quantities, column names and a readable formula. Explain what inputs represent; do not paste mysterious fixture names such as `Actual 160`.
- **Shared components and data boundaries:** Mermaid layered **call-and-data-flow** chart: `Pages & Components`, `AppServices`, `Services / Managers`, and `Persistence` only as relevant. Show actual component containment/consumers, named method calls, the direction of each call, return DTO/entity types and UI parameter types when useful. Use exact verified class names, not invented combined participants such as `Add/Edit Modal`.
- **Ordered/asynchronous calls:** Mermaid **sequence diagram** to show initiators, dependency/order, callbacks, parallel work (`par`/`and` only when verified), and real completion signals. Separate scenarios when one large diagram becomes misleading.
- **Stateful interaction/decision:** Mermaid activity **flowchart** showing actual triggers, guards, and outcomes, including refresh into preselected state when applicable.
- **EF Core schema or relationships:** Mermaid ERD grounded in real entity models. Do not represent request DTOs as tables.
- **Straightforward changes:** a compact paragraph or annotated before/after may be better than a visual.

Use a primary visual when it truly helps. A second smaller visual is justified when it answers a **different** question (e.g., where data comes from versus when it is used). A visual without a clear question, or a dependency inventory that conceals causality, should be dropped. Keep Mermaid compatible with ordinary VS Code Markdown preview and labels legible; never sacrifice accurate type or method names just to shorten them. Use actual C# notation for data types where renderer supports it, e.g. `List<SketchNodCardSetMetricsDto>`; if Mermaid escaping makes this unreadable, put the precise type immediately below the chart instead. Never invent or reverse a call or return edge.

# Causal walkthrough: align text and diagram

When the PR involves a meaningful multi-step flow, use a **brief numbered, indented walkthrough** before the diagram. Use stable step identifiers **1a, 1b, 2a** in both places:

1. **On load / initialization**
   - **1a** Call the first operation, **so that** its returned key/data enables the next step.
   - **1b** Fetch the dependent data, **so that** a new UI control can be populated.
   - **1c** Fetch or project the data needed for subsequent local behavior.
2. **On user action / state change**
   - **2a** Apply the local rule using already-loaded data, **so that** the UI updates without another request.

This is an **illustration of format**, not a prescribed workflow. Use only real operations supported by the PR. If 1a and 1b are concurrent, say so; numbering must not imply a false dependency. Label the matching diagram edges `1a`, `1b`, `2a`, including the actual method and important returned data. Keep arrow directions correct and make request/return paths distinguishable. The list supplies the **why**; the diagram supplies **where/how**. Avoid narrating the same sequence again afterward. If a visual cannot support legible synchronized labels, use the numbered text alone or a small sequence diagram instead.

# Review path: make it easy to inspect files

A guided tour is also a human review guide, not just a feature explanation. Prefer an **easy-to-hard** file order:

1. Dismiss trivial/renamed/generated churn briefly so it doesn't obscure the change.
2. Read **data shapes, DTOs, interfaces and contract changes** to learn what enters and leaves each layer.
3. Read application orchestration and UI composition to understand order and boundaries.
4. Read domain/implementation logic and significant behavioral decisions.
5. Read focused tests and important edge cases, near the code they explain when better.

Adapt the order when the PR's story requires it. For multi-file PRs, supply a concise **Review path** of *explicit, individually clickable file links*, including DTOs, interface files and tests. Group related files on one line if useful but **do not** call them merely "the two DTOs" or "plumbing". Include a few words explaining why to open each group. Mention noteworthy changes to shared callers beyond the original UI.

Link meaningful class/file references on first introduction and link each review-path file. Prefer verified workspace-relative Markdown links with working `#L<number>` fragments where valid; if the source isn't checked out, avoid links that silently show a different revision. Link precise concerns to code evidence. Avoid dozens of repeated links or unverified line numbers. Mermaid nodes need not be clickable if adjacent text links their real source files.

# Report format and brevity

## PR analysis: [#task if available] <specific title>

### Snapshot

Two or three compact bullets: source/target refs, merge base (especially if surprising), unique commits/files/+/- and only meaningful working-tree/target caveats. Never claim false target freshness. Do not devote space to generic branch-history narration or intermediate tool execution.

### Executive summary | 1 minute

- **Purpose:** what the author is accomplishing, incorporating the *useful* intent in commit messages.
- **Before -> After:** user-facing and contract/data-shape changes that matter.
- **Why it matters:** resulting user value or design consequence, not a repeat of the before/after.
- If the core change is a calculation or business rule, a **small meaningful example or comparison** may replace explanatory prose, not be added on top of it.

### Guided tour | 5 minutes

- Open with the **central question**. If relevant, use the aligned `1a/1b/2a` walkthrough and Mermaid diagram early. Otherwise present the chosen table/example/diagram or a short causal narrative.
- Explain key **so-that** relationships and the interesting **why**. Make visible what changed at interfaces and data boundaries. Avoid repeating diagram labels, exhaustive lists of internals, test case dumps or generic explanations of unchanged code.
- Give a short **Review path** with linked files, normally progressing simple/contract -> orchestrator -> implementation -> tests.
- Inline-define unfamiliar domain terms; use an optional 2-4 term glossary only if needed.

### Concerns (optional, after understanding)

Only material, evidence-grounded issues. Label **observed** versus **suspected** and include clickable evidence. Verify business semantics before alleging inverted signs, reversed color meanings, breaking API use, or performance trouble. Distinguish misleading names from incorrect behavior. Omit low-value commit-message cleanup, speculative hypothetical clients and generic "no tests" unless consequential.

### Edge cases worth exploring (optional)

At most two **specific, plausible, consequential** scenarios, grounded in the diff; prefer non-obvious state transitions, ordering, nulls, scale or data distribution. Don't ask to confirm clearly intentional behavior, duplicate concerns, or invent requirements.

# Final quality pass

Before delivering, verify:

- **One minute:** Can the reviewer say what changed, why, and which user-visible behavior or contract is different?
- **Five minutes:** Is the causal chain clear? Did the text explain *so that*, not just *calls*? If numbered flow is used, do the diagram edges match the **same IDs** and directions?
- **Precision:** Are source and target refs correct? Are C# names/types, DTO data flow, UI labels, public boundaries and formula signs verified? Does a rendered diagram remain readable?
- **Reviewability:** Did you dismiss noise, then give a practical order for data/interface changes, orchestration, behavior and tests, with every file explicitly linked?
- **Restraint:** Does each visual earn its space? Are concerns high signal? Have you avoided uncommitted attribution, invented external integrations, extra tool permissions, runtime side effects and secrets?

Style to emulate, not a forced template: "The page now retrieves the product identifier **so that** it can populate the card-set picker; the pending-offers DTO includes assignments **so that** a later selection can be filtered in memory. The user changes the selection and the filter runs locally, without fetching the list again." Always verify the same chain for the actual PR under review.
