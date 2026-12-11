## What it does

`merge-branch` merges your current Git branch into a target branch, helps resolve any merge conflicts, cleans up the merged local branch along with its linked worktree when one exists, and pushes the merged target branch to its remote. It never force-pushes on rejection and never deletes a remote source branch unless you explicitly ask.

## When to reach for it

This skill is **model-invoked**: you can trigger it directly by typing `/merge-branch` (or `$merge-branch` in Codex), or by asking in plain language to merge the current branch and clean up its worktree.

| Situation | What happens |
| --- | --- |
| You specify a target branch (e.g. "merge into `main`") | Verifies clean state, merges via standard `git merge`, resolves conflicts if any, removes the linked worktree and local source branch, then pushes `<target-branch>` to its remote |
| You omit the target branch | Stops and asks which branch to merge into, proactively suggesting `main` (or `master` if `main` does not exist) |
| You want a local-only merge without pushing | Say "local only" or "do not push" and the skill skips the remote push step |

## Worktree-aware merge routing

Git blocks checking out a branch that is already active in another worktree, and deleting the worktree you are currently standing in is error-prone. `merge-branch` inspects `git worktree list` first and routes the merge to the worktree that owns (or can cleanly check out) the target branch, then removes the linked source worktree from the target directory once ancestry is verified.

## Safe cleanup and push guardrails

Cleanup only runs after the merge finishes cleanly with zero remaining conflict markers and verified ancestry (`git merge-base --is-ancestor`). Both the source and target worktrees must be clean before merging, linked worktrees are removed without `--force` so untracked files are never silently wiped, and local branches are deleted with safe `git branch -d`.

After cleanup, the skill pushes the merged target branch with a standard non-force `git push` (setting `-u` on first push if no upstream is tracked, or skipping gracefully if the repository has no remote). If the remote rejects the push (for instance, non-fast-forward or branch protection), it reports the exact error and stops rather than force-pushing.

## Common questions

**What merge strategy does it use?**
Standard `git merge` (fast-forward when possible, merge commit otherwise). If you want `--no-ff` or `--squash`, state that in your request and the skill adapts accordingly.

**What if a merge conflict has two incompatible business implementations?**
The skill resolves clear, mechanical conflicts directly and checks `git diff --check`, but stops to show you both sides and ask which behavior to keep whenever the intended winner is ambiguous.

**Will it delete my primary repository directory if I am not using a worktree?**
No. It distinguishes linked worktrees from the primary worktree using `git worktree list --porcelain` and only removes a linked worktree. When run from the primary worktree, it switches to the target branch, merges, deletes only the local source branch, and pushes the merged target branch.

**What if the repository has no remote or the remote branch is ahead?**
If no remote is configured, the skill skips pushing and tells you the merge stayed local. If the remote branch has newer commits and rejects the push, the skill never runs `--force`; it reports the rejection and suggests pulling/rebasing or opening a PR.

## It's working if

- Omitting the target branch causes the agent to pause and ask, reminding you about `main`.
- Dirty uncommitted changes in either the source or target worktree halt the merge before any branch switch or deletion happens.
- When the target branch is checked out in the primary worktree, the merge executes there instead of failing with a Git worktree checkout error.
- Merge conflicts are resolved cleanly (or escalated when ambiguous) before any cleanup runs.
- After cleanup, the linked worktree (if any) and local source branch are gone, and the merged target branch is pushed to its remote (or safely reported if no remote exists or the push was rejected).

## Where it fits

`merge-branch` is a standalone end-of-branch workflow step for finishing feature or worktree work across Claude Code, Codex, and Antigravity. It pairs naturally after `/implement` or `/code-review` because those skills finish and verify branch work that `merge-branch` then integrates back into your target branch, cleans up, and pushes.
