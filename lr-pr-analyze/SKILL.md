---
name: lr-pr-analyze
description: Explain the committed changes between two local Git refs as a concise, guided technical article for a human pull-request reviewer. Establish the PR's purpose, trace the changed behavior through relevant files, and highlight substantive concerns or overlooked edge cases.
argument-hint: "[target ref] [--source <ref>] [--target <ref>]"
disable-model-invocation: true
---

## Goal

Produce a **guided technical article**, not a classification report or exhaustive code review. Help a reviewer understand the PR quickly, then follow its implementation through the relevant files in a useful reading order.

**Tell the story of the change, not the story of the diff.** Start with the purpose, follow the interaction, request, event, or data flow through the implementation, and finish with the resulting value. Explain architectural decisions as they become relevant to that story. Prefer brevity over comprehensive commentary.

## Git comparison

1. Use the checked-out branch or detached `HEAD` as the default **source**. Accept an explicit source branch or commit without checking it out. Treat a lone unflagged ref after the command as the **target** for backward compatibility; also accept `--source <ref>` and `--target <ref>` or clearly worded equivalents.
2. If the target is unspecified, inspect local refs, the commit graph, and the reflog when available to infer the likely parent/target branch. Do not assume `main`, `master`, or the source's tracking upstream is the PR target. A branch's original parent is not recorded reliably by Git. If plausible targets materially differ, ask for the target rather than choosing arbitrarily.
3. Distinguish the **target ref** from the **comparison point** (merge base). The target may have advanced since the source diverged; the merge base may therefore be an older SHA. If only a comparison commit can be identified, label that SHA as the inferred comparison point, not as a verified PR target.
4. Use only local Git history and locally stored repository content. Do not query GitHub, Azure DevOps, production data, or other external sources. Do not fetch, checkout, modify files, or run tests.
5. Analyze **committed changes only**. Exclude staged, unstaged, and untracked changes. When source differs from `HEAD`, read the source's content through Git (for example, `git show <source>:<path>`), not from the checked-out working tree.
6. Resolve source and target refs to SHAs, calculate their merge base, and inspect the changed files using `git diff <target>...<source>`. Count commits unique to the source using `git rev-list --count <target>..<source>`. Use diff statistics for changed files and added/deleted lines. Explain unusual histories or comparison uncertainty when relevant.
7. Read the actual diff, relevant surrounding code, and commit messages. Use commit messages to understand intent and the evolution of the change, but verify their claims against the code. A well-organized commit sequence may inform the narrative, but do not default to a commit-by-commit report.

## Analyze before writing

- Infer the PR's **purpose** from code and history. Separate observed behavior from inferred intent.
- Recognize **Trivial** (cosmetic or mechanical), **Implementation** (internals changed, behavior preserved), **Behavior** (observable outcome changed), and **Architectural** (significant changes to design or structure). These are internal analysis categories, **not output headings**. A single file can contain several types of change.
- Trace the change as a coherent sequence: what triggers it, how it is processed, which decisions or rules matter, and what the user or system gains. For backend or infrastructure PRs, begin with the relevant entry point, event, or dependency instead of inventing a UI story.
- Identify meaningful tests and introduce them alongside the behavior they verify. Briefly group repetitive, trivial edits to remove noise, preferably in one sentence near the start rather than a separate review section.
- Account for every **non-generated changed file**, but group related or mechanical files in the narrative. Do not produce a second, redundant file checklist.
- Exclude generated files, snapshots, designer output, and similar mechanical artifacts from the manual review tour. Mention meaningful schema or data transformations through the relevant migration or authored code. Do not treat migration logic as disposable merely because it was scaffolded.
- Identify only concrete concerns supported by code. Distinguish confirmed defects from plausible risks. Do not assume an application-service interface is an external public API without repository evidence.
- Consider potentially overlooked edge cases, especially boundary values, state transitions, ordering, concurrency, and real data distributions. Research them in the local code when possible. Do not turn ordinary unknowns or deliberate behavior into questions.

## Output

### Summary

Keep this section concise and factual:

- **Source:** ref and abbreviated SHA (note when different from `HEAD`)
- **Target:** ref and abbreviated SHA, or explicitly unresolved
- **Comparison point:** merge-base SHA and any material clarification about branch divergence
- **Size:** commits unique to source relative to target, files changed, lines added/deleted
- **Working tree:** report status, but explicitly exclude uncommitted changes
- **Purpose:** 2-4 sentences explaining what the PR is trying to accomplish and its scope, drawing on commit messages and code; label inferred intent when appropriate

### Guided tour

Write a **short technical article** with descriptive, numbered stages that a reviewer can follow through the files. This is also the suggested review order; do not append another review-order list.

- Use a logical, progressive narrative, generally from user-visible interaction or system entry point to implementation and final result. Change the starting point when the code's dependencies make another sequence more understandable.
- Each stage should open with a topic sentence explaining *what happens and why it matters*, so the reader can anticipate the details that follow. Each subsequent stage should build on the previous one.
- Explain meaningful **before/after** differences, not just enumerate symbols or code edits. Weave architectural and behavioral implications naturally into the story.
- Name the relevant **relative file paths** inline, preferably as editor-clickable references. Group files that belong to the same step, and put tests next to the behavior they exercise.
- If there is trivial noise worth dismissing, group it briefly at the start of the tour, then focus on substantive changes. Do not let a long trivial-file listing obscure the story.
- Use as many stages as the PR needs, usually 2-5. For a tiny PR, one or two short stages are enough. Do not pad to fill a template.

### Concerns

**After** the guided tour, list only meaningful, evidence-based issues that deserve extra scrutiny. Point to specific code, explain the possible impact, and label suspected risks as such. Do not repeat the entire tour or manufacture concerns. Omit if none.

### Edge cases worth exploring

**Optional.** Include **at most two** consequential scenarios suggested by specific changed logic that may not have been considered. Make each scenario concrete and explain its potential consequence and related file(s). Prefer a scenario the reviewer can investigate, not an open-ended request for confirmation. If it can be resolved from the local repository, resolve it instead of asking.

Do **not** ask generic questions about external APIs, business intent, production volume, or whether clearly deliberate behavior is intended. Raise those only when the changed code supplies a specific reason the answer could affect correctness or performance. Omit the section entirely if nothing important qualifies.

### Generated files excluded

If applicable, identify excluded generated file groups in **one short line**, noting any meaningful migration effects already explained in the tour. Otherwise omit this section.

## Writing constraints

Optimize for getting a human up to speed **fast**. The summary orients; the tour teaches; concerns and edge cases come last. Avoid redundant classifications, duplicated file inventories, repetitive caveats, and speculative filler. Do not claim to have verified production data, external consumers, or test outcomes.
