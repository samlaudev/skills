## What it does

`merge-branch` merges your current Git branch into a target branch, helps resolve any merge conflicts, and cleans up the merged local branch along with its linked worktree when one exists. Everything stays local by default; it never pushes to a remote or deletes a remote branch unless you explicitly ask.

## When to reach for it

This skill is **model-invoked**: you can trigger it directly by typing `/merge-branch` (or `$merge-branch` in Codex), or by asking in plain language to merge the current branch and clean up its worktree.

| Situation | What happens |
| --- | --- |
| You specify a target branch (e.g. "merge into `main`") | Verifies clean state, merges via standard `git merge`, resolves conflicts if any, removes the linked worktree and local source branch |
| You omit the target branch | Stops and asks which branch to merge into, proactively suggesting `main` (or `master` if `main` does not exist) |
| You want a PR or remote push instead of a local merge | Tell the agent explicitly to push or open a PR; `merge-branch` stays local unless asked |

## Worktree-aware merge routing

Git blocks checking out a branch that is already active in another worktree, and deleting the worktree you are currently standing in is error-prone. `merge-branch` inspects `git worktree list` first and routes the merge to the worktree that owns (or can cleanly check out) the target branch, then removes the linked source worktree from the target directory once ancestry is verified.

## Safe cleanup guardrails

Cleanup only runs after the merge finishes cleanly with zero remaining conflict markers and verified ancestry (`git merge-base --is-ancestor`). Both the source and target worktrees must be clean before merging, linked worktrees are removed without `--force` so untracked files are never silently wiped, and local branches are deleted with safe `git branch -d`.

## Common questions

**What merge strategy does it use?**
Standard `git merge` (fast-forward when possible, merge commit otherwise). If you want `--no-ff` or `--squash`, state that in your request and the skill adapts accordingly.

**What if a merge conflict has two incompatible business implementations?**
The skill resolves clear, mechanical conflicts directly and checks `git diff --check`, but stops to show you both sides and ask which behavior to keep whenever the intended winner is ambiguous.

**Will it delete my primary repository directory if I am not using a worktree?**
No. It distinguishes linked worktrees from the primary worktree using `git worktree list --porcelain` and only removes a linked worktree. When run from the primary worktree, it switches to the target branch, merges, and deletes only the local source branch.

## It's working if

- Omitting the target branch causes the agent to pause and ask, reminding you about `main`.
- Dirty uncommitted changes in either the source or target worktree halt the merge before any branch switch or deletion happens.
- When the target branch is checked out in the primary worktree, the merge executes there instead of failing with a Git worktree checkout error.
- Merge conflicts are resolved cleanly (or escalated when ambiguous) before any cleanup runs.
- After completion, the linked worktree (if any) and local source branch are gone, while remote branches remain untouched unless you asked to push.

## Where it fits

`merge-branch` is a standalone end-of-branch workflow step for finishing local feature or worktree work across Claude Code, Codex, and Antigravity. It pairs naturally after `/implement` or `/code-review` because those skills finish and verify branch work that `merge-branch` then integrates back into your target branch and cleans up.
