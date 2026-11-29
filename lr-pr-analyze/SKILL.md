---
name: lr-pr-analyze
description: Produce a guided tour of a Git branch as a pull request. Explain its purpose, classify changes, summarize architectural and behavioral impacts, identify concerns and open questions, and suggest an efficient human review order.
argument-hint: "[target branch or ref, optional]"
disable-model-invocation: true
---

## Goal

Analyze the committed changes on the current Git branch as a pull request. Produce a guided tour that helps a human reviewer understand the **purpose** of the changes, their impact, and an efficient order for reviewing the files.

This is a review guide, not a comprehensive code review. Explain what changed, why it matters, and what deserves human attention. Distinguish observed facts from inferred intent.

## Change classifications

- **Trivial:** Formatting, cosmetic changes, renames, and straightforward additions with no meaningful behavior change.
- **Implementation:** Internal implementation changes that preserve externally observable behavior. Related tests should retain equivalent expectations.
- **Behavior:** Changes to observable outcomes or workflows. Related tests may change their Given/When/Then conditions or expected results.
- **Architectural:** Significant changes to patterns, abstractions, dependencies, data models, or system structure.  Things that cannot easily be undone.

Classify **changes**, not entire files: a file may contain several categories.

## Approach

1. Use the currently checked-out branch, or detached `HEAD`, as the source. Treat any text supplied after the skill command as an explicit target Git ref.
2. If no target is supplied, inspect local branch refs, commit graph, and reflog (if available) to infer the most plausible target or parent branch. Do not assume that `main`, `master`, or the branch's tracking upstream is the PR target. Branch ancestry can be ambiguous; if multiple candidates are plausible, state the uncertainty and ask for the target rather than silently choosing one.
3. Use only local Git commands and locally available repository files. Do not query GitHub, Azure DevOps, production systems, or other external sources. Do not fetch, checkout, reset, modify files, or run tests.
4. Analyze **committed changes only**. Exclude both staged and unstaged changes, including untracked files. Report any uncommitted work separately without including it in the PR analysis.
5. Resolve and report source and target SHAs and their merge-base SHA. The merge base is the **comparison point**, and may be an older commit even if the target branch has advanced. A merge-base SHA does not by itself prove which branch was originally intended as the PR target.
6. Use `git diff <target>...HEAD` (equivalent to diffing the merge base against `HEAD`) for files, content, and line statistics. Use `git rev-list --count <target>..HEAD` for commits reachable from the source but not the target. Explain unusual histories or comparison limitations when material.
7. Inspect the relevant diffs, commit messages, and surrounding code sufficiently to understand the changes and infer their purpose. Do not infer intent solely from filenames or commit titles.
8. Identify architectural and behavioral changes, followed by implementation and trivial changes. Identify specific concerns supported by the changes.
9. Identify **open questions** that a human reviewer, domain expert, or further research should resolve, such as production data characteristics, likely performance at scale, deployment assumptions, compatibility, or business rules. Frame these as questions, explain why they matter, and reference the relevant changes. Do not invent production facts or assert that a hypothetical risk is an actual defect.
10. Identify generated files, snapshots, and designer output. **Exclude generated files from the manual review order**, but report them as excluded and mention material effects they represent. For example, explain what an EF Core migration changes, including schema or data transformations, without asking the reviewer to inspect generated snapshot or designer files.
11. Organize manually reviewable files in a logical review order. Group related files and place tests alongside the functionality they validate. Account for **every non-generated changed file** in the review order, grouping minor files when helpful.

## Output

### Summary

- **Source:** branch/ref and abbreviated SHA
- **Target:** branch/ref and abbreviated SHA, or clearly state if unresolved
- **Comparison point:** merge-base SHA
- **Size:** commits unique to source relative to target; changed files; lines added/deleted
- **Working tree:** note uncommitted changes, if any, as excluded
- **Purpose:** 2–4 sentences explaining what this PR is trying to accomplish and its scope, marking uncertain intent as inferred

### Architectural changes

Summarize meaningful structural changes and reference the relevant files. Omit if none.

### Behavioral changes

Summarize changes to observable behavior or workflows and reference the relevant files. Omit if none.

### Concerns

List concrete, evidence-based issues or potentially problematic changes worth checking. Explain the evidence and potential impact. Separate confirmed defects from suspected risks. Omit if none.

### Questions for the reviewer

List important open questions that cannot be answered confidently from the local repository alone. Prioritize questions affecting correctness, performance, production data, compatibility, deployment, or business intent. For each, state **why it matters** and where in the changes it arises. Do not turn routine unknowns into filler questions. Omit if none.

### Suggested review order

Prefer this progression, adjusting within groups to follow dependencies:

1. **Trivial:** Eliminate noise and establish context.
2. **Architectural:** Understand new structures and patterns.
3. **Behavior:** Follow main functional changes and relevant tests.
4. **Implementation:** Examine internal supporting changes and remaining tests.

For each file or closely related group, give relative file paths (clickable when supported), a concise description, the classification(s), and any specific aspect worth verifying. Cover every non-generated changed file, but group repetitive changes to keep the guide readable.

### Generated files excluded

Briefly identify generated files or groups omitted from manual review. Explain meaningful schema or data effects through their human-authored source or migration files. Omit if none.

## Style and boundaries

Be concise, concrete, and organized around the reviewer's reading experience. Avoid repeating information across sections. Do not claim to have checked production data, external services, or test results. Do not change repository state or run tests unless explicitly requested in a separate task.
