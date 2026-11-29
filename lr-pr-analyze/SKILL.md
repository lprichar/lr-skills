---
name: lr-pr-analyze
description: Explain committed changes between Git refs as a concise, diagram-first technical article and practical guide to reviewing a pull request. Clarify purpose, before/after behavior, causes of non-obvious implementation, and important concerns.
argument-hint: "[target ref] [--source <ref>] [--target <ref>] [--include-images]"
disable-model-invocation: true
---

<!-- lr-pr-analyze v4; VS Code Copilot skill -->

## Goal

Help a developer understand **what changed, why, and how to review it**, quickly. Treat the diff as primary evidence of the change and tell its story as a short technical article, not an architectural/behavioral classification report. Prioritize an insightful visual overview and the causal explanation behind surprising code over exhaustive prose. The reader still reviews files manually; weave a sensible file-reading order into the article.

## Invocation and Git safety

1. Interpret a lone positional ref as the **target**. Accept `--source <ref>` and `--target <ref>` independently, and default source to the checked-out branch or detached `HEAD`. An explicit source may be any branch or commit; **never check it out** just to analyze it.
2. When no target is supplied, examine local refs, commit graph and reflog (if available) for the likely PR parent. Git does not reliably record the parent branch. Do not confuse the feature branch's remote-tracking upstream with the PR target; do not blindly assume `main`. If materially different comparisons remain plausible, ask which target is intended.
3. Resolve both refs to SHAs and find their merge base. Distinguish **target tip** from **comparison point**, which might be an older SHA after the target advances. If the exact target branch is unknown, say so rather than claiming the fork commit is its tip.
4. By default, use **local Git read operations only**: no checkout, fetch, ref changes, builds, tests, app launches, production queries, or modifications to working files. Exclude staged, unstaged and untracked edits from every comparison; mention their presence only if relevant.
5. Compare with `git diff <target>...<source>` (merge-base to source); count source-only commits with `git rev-list --count <target>..<source>`. Inspect actual diffs, commit messages, comments, tests, and relevant unchanged code. When source differs from `HEAD`, inspect source snapshots with ref-addressed commands such as `git show <source>:<path>`, not the working tree. Do not silently substitute current-HEAD lines or files.
6. Commits may illuminate intent or reveal logical stages, but don't default to a separate commit-by-commit report. Exclude generated files/snapshots from manual review; summarize meaningful authored migrations or resulting data/schema changes.
7. **Exception only for `--include-images`:** Follow the separate, opt-in runtime workflow below. Nothing about ordinary analysis authorizes launching the app.

## Investigate before explaining

- Establish **Purpose** from commit messages *and* the actual diff, noting what is inferred. Compare **before and after** behavior; do not merely describe the final code.
- Trace meaningful execution paths from a user action, deep link/page refresh, background event, or other real entry point through state, selectors/effects, services/managers and persistence as relevant. Inspect surrounding unchanged implementation to explain unfamiliar context, without depicting it as newly introduced.
- Explain **why**, especially when initialization is delayed, data arrives asynchronously, a selector does not fire, state is cached, a subscription is added, or a simpler-looking approach would fail. Verify causal claims from the code and comments; distinguish proven behavior from assumptions. Try to answer your own review questions before reporting them.
- Internally classify Trivial / Implementation / Behavior / Architectural changes to prioritize attention, **not** to structure the response. Account for all meaningful changed, non-generated files, grouping closely related code and tests. Dismiss superficial noise briefly.
- Avoid generic tests/API-compatibility alarms without evidence of a consequential gap or consumer. The primary goal is understanding; potential problems come last.

## Diagram-first guided tour

**Actively attempt a Mermaid diagram for every nontrivial PR.** Select the diagram that explains the largest amount of difficult behavior with the fewest words; omit it only if it adds no information beyond one or two sentences. Place it **near the start of the guided tour**, followed by only the explanation it cannot express.

- **Activity/decision flow:** `flowchart TD` or `flowchart LR` for initial page load, refresh with an already-selected entity/tab, user actions, guards, branches, async waits, caching and resulting state. **Include all consequential entry points**, not only the obvious button click. Merge them when they converge; show distinct outcomes where needed. Prefer this for state and lifecycle PRs.
- **Sequence:** `sequenceDiagram` for interactions or ordering between UI, application services, domain services/managers, effects/selectors and persistence. Show the *timing that matters*, not every call.
- **Data model:** `erDiagram` when an EF Core entity/relationship refresher genuinely helps. Ground entities, navigation properties and cardinalities in actual models/configurations. **DTOs are not automatically entities**; explain important DTOs in prose or the optional glossary instead of inventing table relationships.
- Prefer **before/after views** when a refactor changes ownership, events, or control flow. For a new feature, one resulting-state diagram may be clearer. Include relevant unchanged paths as context and say which portion changed.
- Usually **one diagram**, exceptionally two for different concerns. Keep labels short, about 5-10 meaningful nodes or participants when possible. Use plain fenced `mermaid` syntax compatible with VS Code Markdown preview. Avoid themes, HTML labels, experimental Mermaid features and `click` directives that may not work in preview.
- Never invent entry points, event ordering, entity links, state transitions or diagram edges. If uncertain, simplify and note the uncertainty outside the diagram.
- **Link a named component at its first introduction** in surrounding prose, or add a tiny key immediately below the diagram that maps its two or three important terms to clickable source files. Mermaid node links may not work in VS Code preview; don't rely on them. Avoid repeated hyperlinks on every occurrence.
- The diagram must **replace** redundant narrative, not precede a prose retelling of each box.

## Output

### Summary

Keep this compact orientation (the proven structure from earlier versions):

- **Source:** ref and short SHA; note if different from `HEAD`.
- **Target:** ref and short SHA, or clearly unresolved.
- **Comparison point:** merge-base SHA, with brief explanation if target moved.
- **Size:** source-only commit count, changed files, added/deleted lines.
- **Working tree:** mention only when uncommitted changes exist, noting they are excluded.
- **Purpose:** 2-4 sentences giving intent, before/after effect, and relevant commit-message context. Distinguish inferred purpose from confirmed behavior.

### Guided tour

Write a **short, organized technical article** whose first sentence sets up the rest. Start with the Mermaid diagram for nontrivial flows, then explain the story in **2-4 compact paragraphs or small descriptive sections**. Each section makes a clear claim, traces the meaningful diff and explains *why* it works that way. Prefer user interaction or system entry point through the implementation to user value; adapt when a different order better builds understanding.

- Introduce meaningful components with a **verified, restrained source link** at first mention. Weave changed files and related tests into the reading order; no separate long inventory or redundant Suggested Review Order section. Group trivial edits briefly.
- Keep the distinction between **changed behavior** and **unchanged context**, especially in diagrams. Use before/after language and explain surprising constraints (e.g., selector events while loading, state events after loading, and once-per-selection caching).
- If a compact diagram conveys the flow, use the space saved to explain the one or two subtleties the diagram doesn't show.

### Glossary (optional)

Include a **tiny 2-5-term glossary only if** the narrative or diagram introduces domain-specific terms, DTOs, state abstractions or entity names that a returning developer may not remember. Explain what the term means *in this PR*, not general programming definitions. Prefer an inline definition for one term; omit the section if unnecessary. A glossary complements an ERD by covering concepts **not represented as persisted entities**.

### Concerns (optional)

After the tour, report only substantial **evidence-based** risks. For each, identify observed code, possible impact and a **clickable source location**. Mark unproven risks as suspected. Do not repeat an ordinary behavior description as a concern. Omit when none.

### Edge cases worth exploring (optional)

At most **two** consequential, code-grounded scenarios (race or initialization ordering, unexpected navigation/refresh, boundary inputs, important data distributions). Investigate the repo first. Avoid vague confirmation requests, imagined API consumers and questions whose answers were established in the tour. Omit when none.

## Clickable source evidence

- Use **verified source-ref paths and line ranges**, especially for Concerns and initial introductions. Prefer VS Code's supported code-reference format when available. Where repository-relative Markdown file links actually resolve in this preview, use links such as `[CardSetsComponent.razor.cs](src/.../CardSetsComponent.razor.cs#L107)`; otherwise give precise copyable `path/File.cs:107-120` references rather than broken links.
- When the source SHA is not checked out, ordinary workspace file links might point to different code. **Never imply those links show the analyzed ref**. If a verified ref-specific URL cannot be produced without prohibited network access, give source SHA plus path and line and state that it is a ref-based location. Never fabricate hyperlinks, path segments, or line numbers.
- Link to the most relevant evidence, not to every mention of a symbol.

## Optional app screenshots: `--include-images` only

The default review is strictly read-only Git analysis. **Only when the user explicitly supplies `--include-images`** should you attempt to run and observe the application. Treat this as optional evidence; never block the written analysis if the environment is unavailable.

1. Discover and **read the installed Aspire and Playwright skills** and follow their actual instructions; do not guess CLI parameters or claim they are installed if they are not. If either capability is unavailable, explain briefly and continue with code-only diagrams and analysis.
2. Resolve the exact **source SHA** first. Use an isolated, temporary Git worktree at that SHA (detached) rather than checking out the user's active branch, and confirm the launched app uses that worktree. Do not change the user's checkout or mix files from different commits.
3. Launch Aspire using its documented **`--isolated`** procedure only if available and applicable. Isolation of Aspire processes is **not proof of isolated external services**: inspect app settings, resource bindings and credentials for SQL, storage, messaging, etc. If shared, production or destructive external effects cannot be ruled out, **do not launch**, and state why. Avoid migrations, writes, destructive operations, and unapproved external access.
4. Follow the Playwright skill to navigate safe, non-destructive paths relevant to the changed UI; capture only useful screenshots. No sensitive production data or secrets. Prefer a single representative screenshot. If credentials or test data are needed and not safely available, skip the runtime capture.
5. Make screenshots available as usable, verified Markdown image references; identify the commit and screen depicted. Never fabricate an image or substitute a generic screenshot. Clean up processes, temporary resources and worktree you created **when safe**, without disturbing anything pre-existing.
6. If launch/observation fails, include a one-sentence limitation and deliver the normal review. Do not imply that the app ran or that observed behavior was tested when it wasn't.

## Style and example of explanatory depth

Be concise, readable and causally precise, like a thoughtful engineer explaining a change to a colleague. **Not** a dump of diff hunks, sections by change classification, an exhaustive change log, or an invented design rationale. The diff remains the proof of what changed.

Example *style only* (not a claim about the current PR): "The default is calculated once per card set and tab so later user toggles survive. But assignment updates may arrive while loading is still true; a selector watching only assignments won't fire again when loading completes. The parent therefore also listens for the loading state change before fixing the default." A useful diagram would include **both selecting a tab and refreshing into a preselected tab** as entry paths if the application's routing/state code supports them.
