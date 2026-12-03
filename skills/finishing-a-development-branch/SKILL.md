---
name: finishing-a-development-branch
description: >
  Use when implementation is verified and you need to choose the
  branch outcome: merge, PR, keep, or discard. Triggers on: "merge this",
  "create a PR", "squash and merge", "we're done with this branch",
  "clean up the branch", "push this", "get it merged", after
  verification-before-completion passes. Routed by using-superpowers
  or executing-plans at completion.
---

# Finishing a Development Branch

Close development work with explicit integration choice.

## Step 1: Verify

Run full project verification before offering options — unless a full green run already covers the current state (see *Reusing a full run* in `verification-before-completion`). Then cite that run, with its command, commit and result, instead of repeating it.

If verification fails, stop and return to implementation. If the branch holds one commit per task and the output does not show which task broke it, let git find the commit rather than reading every diff:

```bash
git bisect start HEAD <base-branch>
git bisect run <command running only the failing test>
git bisect reset
```

This takes about log₂(N) runs of one test for N commits. It needs a clean working tree. If the failing test was added on this branch, wrap the command in a script that exits 125 (skip) at commits where the test file does not exist yet; otherwise those commits count as bad.

## Step 2: Identify Base Branch

Detect merge base (`main`/`master` or repo default) and confirm if unclear.

## Step 3: Offer Exactly Four Options

1. Merge back to `<base-branch>` locally
2. Push branch and open PR
3. Keep branch/worktree as-is
4. Discard branch/worktree

## Step 4: Execute Safely

### Option 1
- Checkout base
- Pull latest
- Before merging, check `git merge-base --is-ancestor <base-branch> <feature-branch>`. If it succeeds, the merge brings in no base commits: the merged tree is the one Step 1 verified, so skip the re-run and say so. If it fails, base moved on.
- Merge feature branch
- Re-run full verification only if base moved on
- Delete merged branch
- Remove worktree

### Option 2
- Push feature branch
- Create PR with a description that includes:
  - **What changed** — one-paragraph summary of the change set
  - **Why** — the motivation or problem this solves (link to plan doc if one exists)
  - **How to verify** — exact commands or steps a reviewer can run to confirm the change works
  - **Notable decisions** — any trade-offs made, alternatives rejected, or non-obvious choices.
    If `session-log.md` has `[saved]` entries written during this branch's lifetime, extract the Decisions and Rejected bullets from the most recent entry and include them here. This ensures PR reviewers see the "why" without needing to read the log.
- Keep worktree by default (remove only if user asks)

### Option 3
- Keep branch and worktree
- Report exact path and branch name

### Option 4
- Show destructive impact summary
- Require exact confirmation: `discard`
- Delete branch and remove worktree

## Hard Rules

- Never merge with failing tests.
- Never delete work without explicit confirmation.
- Never force-push unless explicitly requested.

## Final Report

Include:
- Selected option
- Commands executed
- Final branch/worktree status
- PR link (if created)
