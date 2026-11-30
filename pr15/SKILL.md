---
name: pr15
description: Explain a Git pull request in one minute and make its important mechanics understandable in five. Analyze committed source-versus-target changes, show concise Mermaid diagrams and clickable code evidence, and optionally capture safe runtime screenshots.
argument-hint: "[target] [--source <ref>] [--target <ref>] [--include-images]"
disable-model-invocation: true
---

<!-- pr15 v1.0 | VS Code Copilot skill | formerly lr-pr-analyze V4.2 -->

# Goal

Help a reviewer understand a PR in **one minute**, then **grok its essential mechanics in five**. The diff is central evidence: show what changed, what it does, and **why** it was implemented that way. Make this a compact, diagram-led technical article that guides a subsequent human file-by-file review, not an exhaustive code review, commit list, or category inventory.

Optimize for diverse PRs: UI-only, workflow/state, backend/service, database/model, refactor, performance, infrastructure, tests. Choose the visualization that actually explains *this* change; do not copy the shape of a previous PR.

# Arguments and Git safety

- Parse `--source <branch-or-SHA>`, `--target <branch-or-SHA>`, and opt-in `--include-images`. A lone positional ref means target. Default source to `HEAD`.
- Resolve exact source and target SHAs from **local** Git. If target is omitted, infer from local refs, graph and reflog; a source branch's tracking upstream is not necessarily the target. Ask only if plausible targets materially change the diff.
- Identify merge base separately from the *target tip*. A supplied target SHA equal to merge base says nothing about whether a named target branch subsequently advanced.
- Read committed changes only: `git diff <target>...<source>`, `git rev-list --count <target>..<source>`, commit messages, comments, code and tests. Ignore staged, unstaged and untracked changes, including the working-tree version of files when source differs from `HEAD`. Read source-ref files via `git show <source>:<path>` as needed.
- For ordinary review do **not** fetch, check out, create/remove worktrees, build, run tests, start services or change files. Exclude generated files from the review tour; mention meaningful migrations/schema transformations. Account for meaningful authored changes without listing noise.
- File and line links must be verified against the source ref. Use clickable workspace-relative links when the workspace is at that source; otherwise use an exact SHA:path:line reference or a verified ref-specific link rather than linking to the wrong version. Link components on first important mention, and risks to exact evidence; avoid link clutter.

# Investigation

- Infer **purpose** from commit messages and diff. Explain concrete before/after, not merely that files moved.
- Trace actual entry points: user click, route load or refresh, background trigger, CLI invocation, API request. Read relevant unchanged code for orientation and code comments for intent.
- For async paths establish who starts calls, sequential versus parallel execution, non-deterministic completion, dispatches, selectors/state notifications, and any real readiness barrier. Never invent joins, ordering or waiting guarantees.
- Find the *causal subtlety*: why an observer is needed, why state is cached or recomputed, why a refactor matters, why a guard is necessary, and why a simpler approach might fail. Explain only what code supports.
- Prioritize changed behavior and user value. Internally classify trivial / implementation / behavior / architecture, but do not output category sections.
- Treat concern as evidence of possible trouble, not generic skepticism. Investigate before posing questions; do not invent external clients or speculative business requirements.

# Visualization rules

**Prefer visuals for nontrivial PRs, but never require a specific diagram type or count.** Mermaid must render in VS Code Markdown preview. Choose from:

- **Sequence:** user-to-UI-to-service/manager, effect dispatch and completion, concurrent loads, error/return, or cross-component call flow. Show concrete initiator(s), `par` only for independently started work, and where readiness is (or is not) guaranteed.
- **Flowchart:** state transitions, guards, caching, actions, validation, navigation/refresh and alternate entry points. Merge paths only when the real code converges.
- **ERD:** important EF Core entities and verified relationships; DTOs are not entities. Add only the relationships needed to understand the change.
- **Before/after:** use a compact paired diagram or short contrasts if architectural ownership or behavior changes substantially.

One diagram is the normal choice. Use two when they answer **different essential questions**, such as sequence (who/when) and flowchart (decision/state), not to satisfy a quota. For a trivial PR, no diagram may be better. Keep diagrams small, labels short, clear, and based on verified code; do not pretend unchanged context is new. No decorative themes, HTML labels or unsupported Mermaid interactivity.

**Diagrams replace words.** Do not narrate every arrow afterward. Provide one brief paragraph for the essential non-obvious causal explanation and one for important before/after or implications, if needed.

# Output: two reading speeds

Use Markdown with these sections, adjusting their weight to the actual PR.

## PR analysis: <short informative title>

### Snapshot

A **compact metadata line or bullets**: Source and SHA, Target and SHA, comparison point (merge base), commit/file/+/- size. Note checked-out ref mismatch or dirty tree only if consequential. Keep execution details out of the lead. Do not describe target movement without evidence.

### Executive summary | 1 minute

- **Purpose:** one short bullet describing the user's or system's goal.
- **Before → After:** one or two bullets saying what actually changed, and the value or tradeoff.
- **Why it matters:** one bullet for the biggest architectural/behavioral insight. Omit if redundant.

Avoid a paragraph hidden inside a bullet. Commit-message-derived intent is valuable, but distinguish inferred intent from observed implementation.

### Guided tour | 5 minutes

Lead with the most revealing Mermaid diagram (or screenshot if it better orients the user). If a second diagram is genuinely needed, place it immediately nearby. Add **1–3 short paragraphs or 2–4 concise bullets** explaining what the diagrams cannot: why the design is surprising, changes from before, and where the reviewer should look. Mention clickable source files naturally in an effective reading order. Do not duplicate the whole Summary or create a separate file-by-file inventory.

For simple PRs, this may be a short before/after and one diagram or no diagram. For complex PRs, add only enough detail to follow cause and effect. Use a tiny **Glossary** (2–4 project-specific terms) only if it removes confusion; otherwise define terms inline.

### Concerns (only if substantive)

Evidence-based, prioritized, with verified source links. Distinguish observed behavior from suspected issue and explain impact in one or two sentences. Do not add perf/API/test warnings by reflex.

### Edge cases worth exploring (only if genuinely useful)

At most two *new* consequential cases anchored in actual code, not reworded Concerns or requests to confirm the obvious. Omit if none.

### Runtime and screenshot notes (only with `--include-images`)

Briefly state whether app was run, actual SHA, isolation, screenshot, safety limitations, and cleanup. Do not expose connection strings, credentials, identities, or sensitive data.

# Markdown report and image embedding

- Render the answer directly in chat **and**, when `--include-images` is used, write a **self-contained Markdown report** alongside any approved, safely sanitized screenshot(s) in a user-visible session artifacts directory **outside the repository** (or a user-designated destination). Do not silently modify tracked files.
- Use a normal relative Markdown image reference in the report: `![Caption](images/screenshot.png)` so VS Code Markdown preview displays it. Use fenced `mermaid` blocks in the same report; avoid relying on chat-only `iframe` representations.
- Provide a link to the Markdown report, not just a filesystem path. Embed the screenshot in the chat when the client supports local images and it contains no sensitive content; otherwise link the report/image and say why it is not embedded. Never print local absolute paths that include secrets or identities unnecessarily.
- If a screenshot contains personal details, emails, authentication tokens or sensitive business data, **redact or mask it before including or publishing**. If trustworthy redaction is not feasible, omit it and explain briefly. Do not screenshot secrets or credential entry.
- Do not put reports, images or temporary artifacts into Git-managed folders unless the user explicitly requests it.

# Optional runtime screenshots: only `--include-images`

Normal PR review is strictly code-only and read-only. Runtime is explicit opt-in, and **failure must not block the written review**.

1. Read the installed Aspire and Playwright skill instructions if available. Do not invent their commands. Use Aspire's documented `--isolated` mode; it isolates processes, **not necessarily SQL, SOAP, Hangfire, storage, email or other external systems**.
2. Never create/remove/prune Git worktrees. Use a user-selected existing linked worktree only. Resolve source SHA; if the active linked worktree is clean and at a different SHA, detach/switch that worktree to the source SHA and verify it. Otherwise skip runtime. Never stash, reset, clean or alter other worktrees. For normal analysis, never switch.
3. Inspect *minimal relevant configuration and startup code* to rule out dangerous side effects. **Never dump `appsettings.Development.json`, environment variables, user secrets, connection strings or credentials to chat/terminal logs.** Inspect safe key names, code wiring or sanitized summaries, not raw values. Use programmatic booleans for local-versus-remote host checks without echoing values.
4. Avoid speculative and repeated environmental audits. In particular, **do not query Hangfire tables, run `sqlcmd`, enumerate production/live data or inspect job queues by default**. Check source registration and startup behavior first. If a runtime dependency or migration risk is material and cannot be verified safely from code, skip the screenshot or ask for narrowly scoped authorization; `--include-images` is **not** permission to inspect arbitrary database tables.
5. Only after a safety check, use the installed Aspire skill to start the AppHost isolated. If jobs, migrations or outbound writes might occur, use a verified safe configuration or decline to launch; never silently disable safety checks or alter app configuration. Use Playwright for a representative read-only path. Prefer a single screenshot that shows the changed UI, with sensitive fields masked before capture. Do not submit destructive actions, hard-code passwords in terminal commands, or disclose authentication secrets.
6. Stop only processes and resources you started, clean up browser sessions and check the worktree is clean. Leave the worktree on the source SHA if switched, and report that fact.

## Assisted Permissions reality

Skill text describes **allowed intent**, not an approval bypass. The host's Assisted Permissions policy may still require approval for commands, SQL operations, browser login and application execution. Do not try to evade it by disguising commands or aggregating commands to avoid review. Reduce prompts instead by reusing approved tooling, choosing minimal safe commands, not launching auxiliary audits, and asking only for narrowly justified actions. Do not expect `--include-images` to authorize credentials or database inspection.

# Style model (not an output template)

"The toolbar moved into the parent, so the parent must initialize the toggle after the required data loads. The effects can finish in either order; the last completion changes the loading state, which gives the parent a reliable point to initialize once per selected tab. The cached key preserves the user's later choice." Explain the *why*, not just the renamed methods. Validate these details for each actual PR; never copy the example as fact.
