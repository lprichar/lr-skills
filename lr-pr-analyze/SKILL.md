---
name: lr-pr-analyze
description: Give a concise, diagram-first guided tour of a Git pull request using source/target refs. Explain purpose, before/after behavior, asynchronous call flow, causal implementation details, and evidence-backed concerns.
argument-hint: "[target ref] [--source <ref>] [--target <ref>] [--include-images]"
disable-model-invocation: true
---

<!-- lr-pr-analyze V4.2 - VS Code Copilot skill -->

## Goal

Help a developer grasp a PR in **one minute** and understand its important mechanics in **five minutes**. The diff is the evidence and the subject: explain **what changed, what caused the new behavior, and why the implementation looks this way**. Write a readable, short technical article, not a category report or line-by-line diff narration. The developer will still review the code file by file.

## Invocation and repository safety

1. Interpret a lone positional ref as **target**; accept `--source <ref>` and `--target <ref>` independently. Default source to `HEAD`. Both refs may be branches or SHA commits; source need not be checked out.
2. If target is omitted, inspect local refs, Git graph, and reflog when useful to infer the likely PR parent. A branch's tracking upstream is not necessarily its PR target; Git does not store parent-branch identity. When candidate targets produce materially different comparisons, ask rather than guess.
3. Resolve source and target to exact SHAs, and identify their merge base. Clearly distinguish **target tip** from the **comparison point**. Do not conclude that a target branch has not advanced merely because the supplied target SHA equals the merge base.
4. Normal analysis uses **local, read-only Git operations**. Never fetch, create worktrees, change checkout, run tests, build, launch the app, or modify files unless the explicit `--include-images` runtime exception below applies. Exclude all staged, unstaged, and untracked changes from analysis.
5. Compare the change via `git diff <target>...<source>`; count commits via `git rev-list --count <target>..<source>`. Read commit titles, substantive diffs, changed tests, code comments, and relevant **unchanged** code for causal context. Use ref-based inspection (`git show <source>:<path>`, etc.) when source differs from `HEAD`; never silently analyze the working-tree version.
6. Exclude generated files/snapshots from the manual review tour; identify meaningful authored migrations and schema/data effects. Account for all consequential non-generated changes without enumerating trivial files at length.

## Investigate the causal chain

- Infer the **Purpose** from commits and diffs, distinguishing intent from what the code proves. Identify meaningful **before -> after** changes, including ownership, control flow, user experience and edge cases.
- Trace the **initiators**: initial navigation, refresh with existing route/state selection, a button click, tab change, background event, etc., as actually supported by code. For each, identify **who dispatches or calls what**, and where that happens.
- For asynchronous flows, inspect effects, async calls, state transitions, selectors, subscriptions and loading counters/flags. Determine whether requests start **concurrently or sequentially**, which completions may arrive in either order, and what genuinely signals **all required data is ready**. Do not assume that a `Loading` flag is a barrier unless code establishes it.
- Pay special attention to why code is non-obvious: initialization deferred until loading finishes, selectors not firing when unrelated state changes, memoization, cache-once rules, retries, race prevention, and why simpler-looking solutions fail.
- Treat changed vs unchanged paths distinctly. Internally classify changes as Trivial / Implementation / Behavior / Architectural for prioritization, but do not make those classifications output sections.
- Investigate plausible problems before listing them. Do not invent third-party consumers, requirements, or API risks without evidence.

## Visual explanation: two complementary questions

**For nontrivial PRs, actively consider a sequence diagram AND an activity/decision flow.** They answer different questions:

1. **Sequence diagram = WHO initiates WHAT, WHEN?** Prefer it when multiple actors, asynchronous operations, effects, service calls, or subscriptions matter. Include the real trigger (e.g. page initialization or refresh), the UI/component, effects, service/manager and relevant state/selector participants. Use Mermaid `par`/`and` for genuinely concurrent work; `alt` for branches; dashed replies or notes for completion. Show the point where loading changes or readiness is established, and who observes it. Explicitly show that independently completed operations can return in either order. **Never depict a guaranteed join or ordering unless the code guarantees it.** If timing semantics are uncertain, label them as uncertain in prose rather than manufacturing edges.
2. **Activity/decision flow = WHAT HAPPENS TO THE STATE?** Use a small Mermaid `flowchart TD` or `flowchart LR` for guards, caching, initial page load/refresh with a selected card set, tab or selection changes, user actions, and outcomes. Merge entry points only where the actual code converges. Prefer a concise decision tree, not five separate top-level boxes connected to the same method when one grouped trigger suffices. Separate unrelated actions such as Include All if they do not participate in default initialization.
3. **ERD = WHAT ENTITIES RELATE?** Use `erDiagram` only if EF Core entity relationships are central. Read models/configuration for actual cardinalities. DTOs are not automatically persisted entities; use prose or a tiny glossary for DTOs.

Aim for **two small diagrams** when sequence/timing **and** state decisions are both essential (as with multiple loading effects and once-per-tab defaults). Otherwise use **one** high-value diagram, or none for a truly trivial PR. Prefer before/after when ownership/flow materially changed. Use plain Mermaid supported in VS Code Markdown previews: no HTML tags in labels, no themes, no fragile Mermaid click syntax; short participant and node names. If two diagrams cannot be read quickly, simplify or drop the less useful one.

**Diagrams must save words.** Do not restate every arrow in prose. After them explain only the key causal subtlety, surprising before/after difference, and practical impact. Include relevant unchanged steps as context but do not present them as new code. Ground every depicted action and causal edge in the inspected source.

Introduce domain terms/components with one **verified, restrained source link** at first use in surrounding prose, or a short 2-3-item key below the diagrams. Do not scatter links across nodes or every symbol mention.

## Output: two reading speeds

### Summary (scan in ~1 minute)

Keep the established compact format:
- **Source:** ref and short SHA; note if different from `HEAD`.
- **Target:** ref and short SHA (or unresolved).
- **Comparison point:** merge base SHA and relevant relationship, without assuming historical movement.
- **Size:** source-only commits, files, added/deleted lines.
- **Purpose:** 2-3 sentences describing the intent and **before/after**, using commit messages and verified diff. Mention absence of changed tests only if significant.
- **Working tree:** only mention uncommitted work if present; exclude it.
- **Screenshots:** only when `--include-images` was requested; otherwise omit.

### Guided tour (deeper read, ~5 minutes)

1. Open with one orienting sentence describing the causal story, not a restatement of Purpose.
2. Put the **sequence diagram first** when initiators, overlapping effects, timing, or service call flow are the hard part; otherwise start with the most enlightening diagram. Follow with a **smaller activity diagram** when it answers a distinct state/decision question. A simple UI-only PR may need just one.
3. Write **one or two compact paragraphs** after the diagrams. Explain the key change, why the non-obvious logic is necessary, and where it lives. Include **before/after** when meaningful. Guide the reader to related files/tests in a natural reading order, grouping trivial removals. Avoid a separate Suggested Review Order or duplicated architectural/behavior sections.
4. If no diagram adds value, use 2-4 short paragraphs that still trace cause and effect. Don't manufacture diagrams for trivial changes.

### Glossary (only if helpful)

Define 2-4 unfamiliar, PR-specific entities, selectors, DTOs, or state abstractions not made clear by diagrams. For one term, define it inline; omit otherwise. Never explain obvious acronyms to an experienced developer.

### Concerns (optional)

After the tour, include only significant, evidence-supported risks. For each, state the observed code, why it might matter, and a clickable verified source location. Mark unproven cases as suspected. Avoid superficial test warnings and questions already resolved by investigation.

### Edge cases worth exploring (optional)

No more than two consequential scenarios grounded in actual code and purpose. Prefer unhandled timing, navigation/refresh, data boundaries, or state transitions. Investigate what can be proven first; omit generic confirmations and unsupported speculation. Don't repeat Concerns in question form.

## Evidence and links

Use repository-relative, actually resolvable Markdown links or supported VS Code code references at the **first important mention** and in Concerns. Verify file paths and line ranges against the **source ref**. For example, `[CardSetsComponent.razor.cs](src/.../CardSetsComponent.razor.cs#L107)` is only a *pattern*, not a link to emit without verifying the path and renderer. If the source SHA differs from the checkout, ordinary workspace links may point to the wrong code; provide an exact `SHA:path:line` reference rather than a misleading link if ref-specific URLs are unavailable. Never fabricate links or line numbers.

## Optional runtime screenshots: only with `--include-images`

Normal analysis is strictly read-only. Running the app is **explicit opt-in** and must never block code-only review.

1. Discover and read the actually installed **Aspire and Playwright skills**; follow their commands and permissions, including Aspire's documented `--isolated` behavior. If unavailable, continue without screenshots.
2. Resolve the exact source SHA. **Never create/remove/prune a worktree.** Verify that the active directory is an existing **linked worktree** (not the main checkout), using `git worktree list --porcelain` and Git metadata. If not, skip execution and report why.
3. If that linked worktree's `HEAD` differs from source SHA, check staged, unstaged and untracked changes first. If **clean**, `git switch --detach <source-sha>` in **that worktree only**, verify HEAD, and leave it there afterward. If dirty or unsafe, skip screenshots. Never stash/reset/clean, alter another worktree, or switch commits for ordinary analysis.
4. Before launch inspect AppHost configuration and its effects: migrations, jobs, external SOAP/HTTP services, SQL, storage and messaging. `--isolated` processes do **not** guarantee isolation from external dependencies. If outbound writes, shared/production data or background side effects cannot be ruled out or explicitly authorized, **do not run**. Never assume a developer-local database makes every external service safe.
5. If safe, use the Aspire skill to launch isolated, and Playwright to visit a representative **non-destructive** UI path and capture a verified screenshot. Never expose secrets or production data. Prefer a single useful image, identified by exact source SHA and screen. Stop only processes/resources you started. If any step fails, add one short screenshot limitation and complete the code-only review.

## Example of explanatory depth (style only)

"The default is cached once per card set and tab so the user's manual toggle survives subsequent changes. Candidate and assignment loads are started independently, so their completion events may arrive in either order. If the selector fires while loading is still true but not again when loading finishes, the parent must observe the loading-state transition to initialize safely."

A sequence diagram should make **who dispatched the loads, which effects report completion, and which observer retries initialization** visible. A small activity diagram should then capture **already initialized? / still loading? / compute and cache**. Confirm those exact relationships from the source under review rather than copying this example as fact.
