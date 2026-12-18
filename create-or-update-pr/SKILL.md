---
name: create-or-update-pr
description: Create a draft pull request, update an open pull request, or create a PR stack. Use when the user asks to create, open, update, refresh, or sync a PR for local branch work. Preserve the review state of existing PRs. Never mark a draft PR ready for review. Use commits and author context to explain intent and expected invariants.
---

# Create or Update PR

Create or update the PR for the current branch. Create new PRs as drafts. Preserve each existing PR's draft or ready-for-review state.

IMPORTANT: Push and open PRs or deltas as fast as possible. Defer local checks and pre-commit hooks until after opening so CI can build in parallel. Skip other nonessential work that delays opening.

## Workflow

1. Confirm the repository, branch, upstream, and working-tree state with `git status --short --branch --untracked-files=all`.
2. Check for an open PR for the current branch. If one exists, check its draft status and stack membership. Read its title and body to retain applicable author-provided intent and invariants.
3. Push the branch if needed. If you must choose a remote, ask first. For an existing stack, follow [PR Stacks](#pr-stacks).
   - Before each push, including fixes, fetch the remote heads you will update. For each published branch, verify a fast-forward with `git merge-base --is-ancestor <remote-head> <new-head>`.
   - For a non-fast-forward update, stop if the remote head differs from the SHA recorded before the rewrite. Require explicit user approval for this rewrite unless it is a required descendant rebase. For that rebase, verify with `git range-diff` that follow-up changes are separate commits.
4. Determine the PR base branch from the existing PR, the user request, or the repository default branch.
5. Inspect the commit range from the base branch to `HEAD`, including each commit subject, body, and patch. Use the conversation and relevant code to understand the intended behavior and constraints.
6. Build the PR title and body from the commits and author context using the rules below.
7. If an open PR exists, update its title and body. Preserve its draft or ready-for-review state. Do not convert a ready PR to draft. Do not mark a draft PR ready for review.
8. If no open PR exists, create a new PR as a draft. Never create a ready-for-review PR.
9. After opening the PR, run local checks, including checks normally run by pre-commit hooks, while CI builds. Fix related failures and push fixes.
10. Report the PR URL, whether you created or updated it, and the base and head branches. For a new PR, state that you created it as a draft. If you drafted text without confirmed author review, identify that review as remaining work.

## PR Text Rules

Write a short title that names the intended outcome. Lead the body with the author's intent: the problem, the desired behavior, and why the change helps. State the expected invariants: behavior, guarantees, or constraints that must hold after the change. Include relevant conditions.

Use implementation details only when they help the reviewer understand the intent or assess the invariants. Do not substitute a paraphrase of the diff for that explanation. Ground statements in author context and the code. Do not invent intent or guarantees. If missing intent materially affects the description, ask the author.

Preserve applicable author-provided intent and invariants when updating text. Model-generated text needs a second pass by the human author, with edits when needed. Do not claim human authorship or review without evidence. The human author remains responsible for the change and for failures.

Format the PR body as Markdown. Put backticks around code references, file paths, command names, identifiers, and Gradle module or task paths such as `:abc:def`. Apply this rule to text from existing commit descriptions too. Do not amend the source commits. To prevent command substitution, pass bodies that contain backticks as single-quoted shell arguments, through a body file, or through a GitHub connector.

Do not insert line breaks to limit line length. Keep each prose paragraph or list item on one line. Let GitHub or another rendering tool wrap text. For text from existing commit descriptions, join line breaks inserted only to limit line length. Do not amend the source commits. Preserve intentional Markdown structure, including paragraph breaks, headings, separate list items, blockquotes, fenced code blocks, and tables.

If the branch has exactly one commit in the PR range:

- Use the commit title and description when they meet the rules above.
- If either is insufficient, write concise PR text from the author context and patch. Do not amend the source commit.

If the branch has multiple commits in the PR range:

- Generate a concise PR title that names the overall intended outcome.
- Start the body with the overall intent and expected invariants. Follow it with one section per commit, in commit order:

```markdown
**Commit 1 title:**
Commit 1 description

**Commit 2 title:**
Commit 2 description
```

- Use each commit's subject as the section title.
- Use each commit's body as the section description.
- If a commit body does not explain its intent and relevant invariants, use author context and its patch to write that explanation. Avoid repeating the opening summary.

### PR Stacks

Before publishing a head change in an existing stack, follow the `PR stacks` section of `$address-pr-comments` from discovery through verification. Apply it to pushes for local-check fixes too. Rebase and publish affected descendants within the user's branch and push limits.

When the user asks to create a PR stack in a GitHub repository, also create a native GitHub stack. Set each upper PR's base to the head branch of the PR below it. After the PRs are open, reuse a matching native stack or create one with `POST /repos/{owner}/{repo}/stacks`, passing the PR numbers from base to tip in `pull_requests`. You can also link the PRs on the GitHub website. [GitHub Stacks API](https://docs.github.com/en/rest/pulls/stacks#create-a-pull-request-stack) · [GitHub website workflow](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-stacked-pull-requests#turning-existing-pull-requests-into-a-stack)

Verify the native stack's membership and order on GitHub before reporting completion. If GitHub blocks creation, report the blocker.

When creating or updating a PR stack, apply these rules to every PR:

- Prefix the title with its one-based position and the total number of PRs, for example `(7/7) This is the title`.
- Add a `## Stack` section to the body. List every PR from tip to base. Mark the current PR with `__->__`. Wrap the section in `codex-pr-stack` comments:

```markdown
<!-- codex-pr-stack:start -->
## Stack
* #123
* __->__ #122
* #121
<!-- codex-pr-stack:end -->
```

## Draft Safety

- For a new PR, always pass the draft option, such as `--draft` with `gh pr create` or `draft: true` with the GitHub connector.
- For an existing PR, preserve its review state. Do not use draft/ready conversion commands when updating its title, body, labels, reviewers, or metadata.
- Never use this skill to mark a draft PR ready for review.
- If a requested action would change an existing PR's review state, ask the user for a different workflow. Do not change that state.
