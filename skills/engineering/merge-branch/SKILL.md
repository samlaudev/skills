---
name: merge-branch
description: Merge the current Git branch into a target branch, resolve any merge conflicts, clean up the source branch and its linked worktree (if present), and push the merged target branch to its remote. Use whenever the user asks to merge the current branch into another branch, merge into main/master/develop, finish a worktree by merging it back, or merge and clean up a feature branch and worktree, including Chinese requests like "合并当前分支", "把当前分支合到 main", "合并分支并清理 worktree", or "合完删分支". Works across Claude Code, Codex, and Antigravity.
---

# Merge Branch

Merge the current Git branch into a specified target branch, resolve conflicts if they occur, safely clean up the linked worktree (if any) and the merged local source branch, and push the merged target branch to its remote.

## Safety Principles

These guardrails prevent accidental data loss during branch merge, cleanup, and push:

- **Never discard uncommitted work**: If the source worktree or target worktree has uncommitted changes, stop and ask the user whether to commit, stash, or abort before touching branches or removing any worktree.
- **Never delete before verifying the merge**: Only remove the linked worktree and delete the local source branch after confirming the merge succeeded cleanly and all commits are integrated.
- **Safe branch deletion**: Use `git branch -d` so Git itself verifies full ancestry before deleting. Only use `-D` if the user explicitly requested a `--squash` merge and you have verified the squash commit landed on the target branch.
- **Safe remote push**: After cleanup, push only the merged target branch with a normal (non-force) push. Never run `git push --force` or `--force-with-lease` automatically, and never delete a remote source branch unless the user explicitly asks. If the user asks for a local-only merge, skip pushing.

## Workflow

### Step 1: Inspect Git and Worktree State

Gather the current repository state using read-only commands before making any changes:

1. Verify you are inside a Git repository (`git rev-parse --is-inside-work-tree`) and get the current worktree root (`git rev-parse --show-toplevel`).
2. Get the current branch (`git branch --show-current`). If `HEAD` is detached, stop and tell the user; do not guess a branch name to merge or delete.
3. Check working tree cleanliness (`git status --porcelain`). If dirty, stop and ask the user how to handle the uncommitted changes (commit, stash, or abort) before proceeding.
4. List all worktrees (`git worktree list --porcelain`) to identify:
   - The **primary worktree** (the first entry in the list).
   - Whether the current directory is a **linked worktree** (distinct from the primary worktree).
   - Which branch is checked out in each worktree.
5. List local branches (`git for-each-ref --format='%(refname:short)' refs/heads/`) to check whether `main` (or `master`) and any requested target branch exist.

### Step 2: Confirm the Target Branch

- **If the user specified `<target-branch>`**:
  - If `<target-branch>` equals `<source-branch>`, stop and report that you are already on `<target-branch>`.
  - Confirm `refs/heads/<target-branch>` exists locally. If it only exists on a remote (such as `origin/<target-branch>`), ask the user whether to create a local tracking branch first or pick a different target.
- **If the user did not specify `<target-branch>`**:
  - Stop and ask which target branch to merge `<source-branch>` into.
  - Proactively suggest the default branch: if `main` exists, ask whether they want to merge into `main` (if `main` does not exist but `master` does, suggest `master` and note that `main` is absent). Wait for the user's reply before running any mutating Git command.

### Step 3: Select Where to Run the Merge

Git does not allow checking out a branch that is already checked out in another worktree, and you should not run a merge inside a linked worktree you are about to delete. Pick `<target-dir>` based on the worktree layout:

| Worktree layout | Target directory (`<target-dir>`) | Pre-merge check |
| --- | --- | --- |
| `<target-branch>` is already checked out in another worktree | That worktree's path | Run `git -C <target-dir> status --porcelain`. If dirty, stop and warn the user. |
| Current directory is a linked worktree, and `<target-branch>` is not checked out anywhere | The primary worktree | Check `git -C <primary> status --porcelain`. If clean, run `git -C <primary> checkout <target-branch>`. If dirty on another branch, stop and ask the user how to proceed. |
| Current directory is the primary worktree (no linked worktree for `<source-branch>`) | Current directory | Run `git checkout <target-branch>`. |

### Step 4: Merge the Source Branch

Run the merge from `<target-dir>` using standard `git merge` by default (fast-forward when possible, merge commit otherwise), unless the user explicitly requested another strategy such as `--no-ff` or `--squash`:

```bash
git -C <target-dir> merge <source-branch>
```

### Step 5: Resolve Merge Conflicts (If Any)

If `git merge` stops with conflicts:

1. List conflicted files (`git -C <target-dir> diff --name-only --diff-filter=U`).
2. Read each conflicted file around the `<<<<<<<`, `=======`, and `>>>>>>>` markers. When intent is unclear, check commit history on both sides (`git -C <target-dir> log --oneline <target-branch>..<source-branch>` and recent commits on `<target-branch>`).
3. Resolve clear, compatible conflicts directly so both sides' intent is preserved and no conflict markers remain.
4. **Escalate ambiguous conflicts**: When both sides make mutually exclusive product or logic changes and the intended winner is unclear, show the two versions concisely and ask the user which behavior to keep before finalizing.
5. Verify zero conflict markers remain (`git -C <target-dir> diff --check`), stage all resolved files (`git -C <target-dir> add <files>`), and complete the merge (`git -C <target-dir> commit --no-edit`).
6. If the repo has a fast verification command (such as unit tests or typecheck) and conflict resolution was non-trivial, run it to make sure the resolved merge still passes.
7. If the user asks to cancel or conflict resolution cannot safely proceed, restore the repository with `git -C <target-dir> merge --abort` and stop without deleting any worktree or branch.

### Step 6: Verify and Clean Up

Execute cleanup only after confirming the merge completed cleanly:

1. Verify no merge is still in progress (`git -C <target-dir> rev-parse -q --verify MERGE_HEAD` returns nothing).
2. For standard or `--no-ff` merges, verify ancestry (`git -C <target-dir> merge-base --is-ancestor <source-branch> <target-branch>`).
3. **Remove the linked worktree (if applicable)**:
   - Only remove `<source-worktree>` when it is a linked worktree (never attempt to remove the primary worktree).
   - Run the removal from `<target-dir>` without `--force`:
     ```bash
     git -C <target-dir> worktree remove <source-worktree>
     ```
   - If removal fails because of untracked files left behind in `<source-worktree>`, list them and ask the user before using `--force`.
4. **Delete the local source branch**:
   ```bash
   git -C <target-dir> branch -d <source-branch>
   ```
   (Only use `-D` when the user explicitly chose `--squash` and the squash commit is verified on `<target-branch>`.)

### Step 7: Push the Merged Target Branch

Skip this step only if the user explicitly requested a local-only merge. Otherwise, push `<target-branch>` from `<target-dir>`:

1. Check upstream tracking (`git -C <target-dir> rev-parse --abbrev-ref --symbolic-full-name <target-branch>@{upstream}`) and configured remotes (`git -C <target-dir> remote`).
2. Choose the right push action:
   - **Upstream already configured**: run `git -C <target-dir> push`.
   - **No upstream configured, single remote (or `origin` exists)**: run `git -C <target-dir> push -u <remote> <target-branch>` (prefer `origin` when multiple remotes exist; if ambiguous and no `origin`, ask the user which remote to push to).
   - **No remote configured at all**: skip pushing gracefully and note that the repository has no remote so the merge remains local.
3. **Handle push failures safely**: If `git push` fails (for example, non-fast-forward rejection because the remote is ahead, auth error, or branch protection), **never force-push**. Report the exact error and suggest safe next steps (such as pulling/rebasing or opening a PR) so the user can decide.
4. Do not delete the remote source branch (`git push <remote> --delete <source-branch>`) unless the user explicitly asked for it.

### Step 8: Summarize the Result

Report concisely:
- Merge result: `<source-branch>` merged into `<target-branch>` (fast-forward or merge commit SHA).
- Conflicts: list of conflicted files and how each was resolved, or "None".
- Cleanup: linked worktree removed (path, or "No linked worktree") and local branch `<source-branch>` deleted.
- Remote push: pushed target remote/branch and commit SHA, or why pushing was skipped or failed (such as no remote configured, user requested local-only, or non-fast-forward rejection).
- Reminder: if the user's current shell was inside the removed worktree, mention `<target-dir>` so they can switch to it.
