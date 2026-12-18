---
name: commit-changes
description: Commit staged and unstaged local changes with a clear title and a description that explains why they matter. Use when the user asks to commit, including the commit step of a push, pull request, publish, or yeet workflow. For those workflows, complete this skill before publishing.
---

# Commit Changes

Commit the current local changes with a clear message.

## Workflow

1. Confirm the repository, branch, and working tree with `git status --short --branch --untracked-files=all`.
   - For a published branch, check the open PR's `isDraft` flag. If the PR is ready for review or its state is unknown, append a new commit unless the user explicitly requests a rewrite for this operation.
   - For a stacked PR, finish any required rebase onto its updated parent before adding follow-up changes.
2. Inspect staged changes with `git diff --cached --stat` and `git diff --cached`.
3. Inspect unstaged changes with `git diff --stat` and `git diff`.
4. Inspect relevant untracked files before staging them. Include source and documentation files that belong to the change. Do not add ignored files, secrets, credentials, build output, or unrelated artifacts.
5. Use the conversation and recent repository context to understand the change and its purpose. If the diff is not enough, inspect nearby code or recent commits.
6. If changes are ambiguous or clearly unrelated, ask the user before staging or committing them.
7. Stage the local changes that belong to the requested commit, including previously unstaged files.
8. Review the staged diff. Create the commit.
9. Report the commit SHA, subject, and any remaining local changes.
10. If the user also requested a push, publication, or pull request, continue that workflow after the commit report.

## Commit Message

Write a short imperative title that names the intended outcome. Follow it with a description paragraph or short bullet list.

Preserve applicable author-provided intent and invariants. Treat model-generated text as a draft for the author's review. Do not claim human authorship or review without evidence.

The description must:

- Explain the author's intent: the problem or purpose and the intended outcome.
- State relevant expected invariants: behavior, guarantees, or constraints that must hold after the change.
- Explain the implementation mechanism only when needed to understand the intent or invariants. Do not paraphrase the diff or invent intent or guarantees.
- Wrap code references, file paths, commands, identifiers, and Gradle module or task paths such as `:abc:def` in backticks.
- Keep each prose paragraph or list item on one line. Preserve intentional Markdown structure. Let the renderer wrap text; do not add line breaks to meet a line limit.
- Omit verification details such as tests, lint, formatting, or build commands.

If a message contains backticks, use single-quoted shell arguments or a message file to prevent command substitution. Use a non-interactive commit command:

```bash
git commit -m 'Concise imperative title' -m 'Explain why the change is important or helpful. Mention what changed only as needed for context, and wrap references like `FormatCommand` and `:abc:def` in backticks.'
```
