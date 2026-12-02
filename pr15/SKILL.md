---
name: pr15
description: Explain a Git pull request in one minute and its important mechanics in five. Use committed diffs, purposeful visual explanations, business-rule comparisons, layered call/data-flow diagrams, and clickable code evidence; optionally capture safe runtime screenshots.
argument-hint: "[--task <number>] [--source <ref>] [--target <ref>] [--include-images]"
disable-model-invocation: true
---

<!-- pr15 v2.0 | VS Code Copilot user skill -->

# Mission

Help a human understand **what changed and why** in one minute, then **how it works** in five. Write a concise, journalist-like guided tour of the PR, grounded in its committed diff and surrounding code. Preserve the diff's before/after story. Explain difficult causal relationships, not just files, categories or calls. Guide an eventual file-by-file review without replacing it.

**Find the central insight before choosing a format.** Ask internally: *What is the single most important thing a reviewer must understand about this PR?* Choose the shortest combination of text, diagram, table or concrete example that makes it obvious. A visualization that merely draws dependencies or restates the prose is worse than none.

# Arguments and source selection

- Accept `--task <number>` (optional), `--source <local-ref-or-SHA>` (defaults to `HEAD`), `--target <local-ref-or-SHA>` (optional), and `--include-images` (opt-in runtime screenshots). A lone positional ref is the target, for backward compatibility.
- Resolve exact source and target SHAs using local Git. If target is omitted, infer the likely parent from branch graph, refs and reflog; never blindly equate the tracking upstream with PR target. If ambiguity materially changes the diff, state the uncertainty and ask instead of silently choosing.
- Distinguish **target ref tip** from **merge base**. A target SHA equal to the merge base does not prove the named branch has not since advanced.
- Compare committed content at the *supplied refs*: `git diff <target>...<source>` for file/content changes and `git rev-list --count <target>..<source>` for source-only commits. Read commit messages, code comments, tests and related unchanged code. Ignore uncommitted work for PR attribution.
- **Context reads are allowed.** Search and read repository working-tree files, including unchanged files, to navigate and understand relationships. However, if working-tree content is dirty or checked out at another ref, use `git show <source>:<path>` / `git grep <pattern> <source>` for authoritative source-commit evidence. Never treat a working-tree edit as a PR change. This distinction is important for Assisted Permissions.
- Normal analysis is read-only: no fetch, checkout, worktree creation/removal, build, tests, app launch or project-file edits. Generated files are excluded from manual review, but explain meaningful migration/schema/data transformations.
- `--task` is a report identifier, not permission to query an issue tracker. Use it in the report heading, e.g. `#4352: Choose a sketch card set`; request a matching session title *only if the host supports setting it*, otherwise do not claim the session was renamed.

# Investigate the change

1. Derive **purpose** from the diff and commit messages. Contrast before and after and identify user/system value. Distinguish intent inferred from commits from verified behavior.
2. Find real entry points: page load/refresh, user action, handler, scheduled action, API request, migration. Explain only the relevant unchanged system context.
3. **Prioritize data shapes and boundaries:** inspect changed DTOs, entities, properties, optionality, validation attributes, mappings, query projections, serialization, and schema; and changed interfaces, method signatures, contracts and responsibility across UI / AppService / service / manager / persistence. Say what crosses each boundary, who validates/transforms it, and what's newly required or returned. Do not invent external consumers merely because an interface is public.
4. Find structural reuse: which *actual* pages/components consume a shared component, which services it calls, which manager performs domain work, and what DTO/entity comes back. Distinguish composition, dependencies, runtime calls and data responses.
5. For async flows identify who initiates each operation, independent vs sequential work, arbitrary completion order, state/selector notifications, error paths and **the actual condition that makes results ready**. Never invent a wait/join or imply ordering that code does not enforce.
6. Find the surprising **why**: why caching, guard, event subscription, extra mapping or type change exists; what simpler implementation fails to handle. Verify by reading tests and relevant comments.
7. Classify internally as trivial / implementation / behavior / architecture, but don't organize output by these labels. Group noise, connect important files to the explanation, and keep all meaningful authored changes accounted for.

# Choose the right explanation

Before rendering any visual, formulate the *question it answers*. Show the outcome, not just a code-dependency inventory. Prefer these in roughly this order **as appropriate to the PR**:

- **Business rules / distinct scenarios:** a compact before/after or scenario table (Add vs Edit, existing vs legacy, authorized vs read-only). Keep rules anchored in specific DTOs, services and code.
- **Numerical or validation changes:** one or two concrete **Given / When / Then** examples, ideally based on tests. Show actual inputs and before/after outputs. Example: 100 required, 100 accepted, 10 sent => prior waste 0%, new waste 10% *if that matches the implementation*. Never fabricate expected values.
- **Shared components, data shapes and boundaries:** a **layered Mermaid flowchart** with subgraphs `Pages & Components`, `AppServices`, `Services / Managers`, optionally `Persistence`. Show actual component composition and consumers, precisely named method calls, and labeled return DTOs/entities. Use distinct arrow styles or clear labels for **contains/uses**, **calls**, and **returns data**. Verify *every* class/method/type; don't collapse separate Add and Edit modals into a fictitious `Add/Edit Modal` class. Highlight changed edges/nodes by concise annotation, not excessive decoration.
- **Asynchronous interactions:** Mermaid **sequence diagram** with exact, distinct participants, real initiators, `par/and` only where operations truly proceed independently, completion/dispatch notifications and the readiness condition. Show meaningful entry paths, including refresh into a selected state when applicable.
- **Decisions, state transitions or lifecycle:** Mermaid **flowchart** with actual guards, alternate entry paths, user choices and outcomes. Do not omit the source of a state change or invent a trigger.
- **Entity relationships:** Mermaid **ERD** based on EF models, highlighting verified key relations and schema changes. Do not draw DTOs as EF entities.
- **Simple change:** a short, well-written paragraph may be the best visualization.

Use the smallest effective number of visuals. One is common, **zero is fine, two or several small focused visuals are fine when they explain different necessary questions**. Never force a sequence diagram when the real insight is a business rule or shared architecture. Consider before/after diagrams when ownership or boundary changes matter.

Mermaid must work in ordinary VS Code Markdown preview: simple syntax, short readable labels, no HTML or tool-specific rendering extensions. **Use precise class names** for participants; add human-friendly labels only without changing identity. If showing `CardSetIdChanged(null)`, explain *why the selected card set is cleared* rather than leaving a cryptic call. Show unchanged supporting pieces as context, not as changes. Diagrams should **replace redundant prose**, not multiply it.

# Clickable evidence

- Link important components/classes on first introduction and every item in the review path, including **each DTO by its actual filename**. Link specific methods and concerns to verified source lines when supported by the client. Use the working repository's valid relative paths and line fragments (`#L123`) only if they resolve to the analyzed source; otherwise use ref-specific permalinks or explicit `SHA:path:line` and avoid misleading links.
- Avoid links on every repetition. Mermaid node text need not be clickable; introduce the exact file via an adjacent concise link or legend.
- Do not cite an invented type, file, method, call, test or line number.

# Output: two reading speeds

## PR analysis: [#task when given] <specific descriptive title>

### Snapshot

Very short source SHA, target SHA, merge base, commit/file/+/- count, and meaningful working-tree/ref caveats. No inflated execution narrative.

### Executive summary | 1 minute

- **Purpose:** one crisp sentence, grounded in diff and commits.
- **Before -> After:** one or two scan-friendly bullets of the key behavioral/structural change.
- **Why it matters:** the key user benefit, data contract, business rule or architectural implication, only if not already obvious.
- If relevant, use a **small business-rule table or one concrete before/after numerical example here** instead of another paragraph.

### Guided tour | 5 minutes

- Start with the single most explanatory visual/diagram, table, screenshot, or contrast. State the question it answers in a short introductory sentence.
- Follow with **1-3 short paragraphs or 2-5 concise bullets** about causal details, changed interfaces/data shapes, important boundaries, and before/after. Avoid narrating every diagram arrow.
- Weave file review order naturally into the narrative; for a multi-file change optionally add a compact **Review path** with explicit clickable files in suggested order (including DTOs and tests), not anonymous references like "the two DTOs." Remove noise early and keep generated files out.
- Define unfamiliar domain terms inline; add a 2-4 item Glossary only when necessary.
- Prioritize the one-minute insight. Make five-minute details available but not mandatory to understand the main change.

### Concerns (only material, after the tour)

State observed vs suspected, likely impact, and clickable evidence. Investigate first. Don't automatically warn about external APIs, missing tests, perf or hypothetical clients. Keep concise.

### Edge cases worth exploring (optional)

At most two consequential scenarios grounded in changed code and intent, preferably unconsidered input, transitions, ordering, nulls, scale or permissions. Never merely ask whether clearly intentional behavior is intended, and never restate Concerns.

### Runtime / images (only if `--include-images`)

State runtime SHA, whether launched, screenshot status, safety limitation and cleanup in 1-3 short bullets. Put this **last**, not in the executive summary unless the screenshot directly illustrates the main outcome.

# Markdown report & optional runtime screenshot

- Without `--include-images`, answer directly in chat; write a Markdown artifact only if requested or helpful in the active client. With it, produce a standalone Markdown report **outside tracked repository files**, using standard fenced `mermaid` and relative image links `![Caption](images/view.png)` so ordinary VS Code Markdown preview works. Provide a working link to the report; **embed sanitized screenshots in the report** rather than merely listing filename or absolute path. If chat supports embedding sanitized local images, include them there too.
- Read the locally installed **Aspire and Playwright skills** before executing anything. Use their documented commands, with Aspire `--isolated`; do not assume it isolates external databases, SOAP, Hangfire, jobs, storage or email.
- Never create/remove/prune worktrees. For screenshots, use the **user-selected linked worktree** at the exact source SHA. If clean and on another commit, switch that existing linked worktree to the exact source SHA, verify, and leave it there afterward. If not a linked worktree or not clean, skip runtime and continue the review. No stash/reset/clean. Normal review never switches.
- Inspect only **minimal startup/configuration evidence** needed to evaluate side effects. Never print raw development settings, environment variables, secrets, credentials or connection strings, even in intermediate terminal output or session traces. Never put passwords into commands or command history. Favor code inspection and safely sanitized summaries; never assume local DB means safe side effects.
- Do not inspect Hangfire tables, query a live database, enumerate jobs or perform environmental audits by default. If a real unresolved migration/background job/outbound-write risk exists, require verified safe isolation or skip runtime. Do not run migrations, create/edit data, send messages or trigger business actions merely to get a screenshot. Do not bypass TLS verification for convenience.
- Capture only a representative **read-only UI**, after preventing sensitive data from appearing; redact before saving/embedding if needed. If reliable redaction isn't possible, omit screenshot and explain. Stop only processes started by this run, close the browser, verify worktree cleanliness.
- `--include-images` authorizes *attempting the safe workflow*, not unrestricted access to databases, credentials, external services or permissions. Assisted Permissions is enforced by the host. Never circumvent it; reduce prompts by avoiding unnecessary exploration and using narrowly scoped actions.

# Output quality check

Before answering, check: (1) Can someone state the PR's central change in one minute? (2) Does each visual answer a distinct question faster than prose? (3) Are data shapes, business rules and boundary changes prominent when material? (4) Do diagrams use real class names, correctly distinguish calls/composition/data returns, and show actual causal sequencing? (5) Are all review-path file references clickable and accurate? (6) Are claims supported by source-ref evidence, with no uncommitted attribution or leaked secrets?

**Style model, not a template:** "The toolbar moved into the parent, so the parent must initialize the toggle after all required data loads. Those loads can finish in either order. The final completion changes the loading state, allowing the parent to initialize once per card set and tab without overwriting the user's later choice." Explain the **why** whenever the design initially looks surprising; verify such facts for each different PR.
