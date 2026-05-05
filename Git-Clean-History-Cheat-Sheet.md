Use this workflow when we want the Git history graph to stay clean and easy to read.

The basic idea:

- `main` is the latest published production code.
- `stage` is the shared branch that feature branches should start from.
- Your feature branch should be rebased onto `stage`, not merged with `stage`.
- After publish, we reset `stage` back to `main` so future work starts from a clean base.

## Words Used In This Doc

- `origin/main` means the remote `main` branch.
- `origin/stage` means the remote `stage` branch.
- `HEAD` means the commit you are currently on.
- `your-feature` means your own branch name. Replace it with the real branch name.
- `env/feat1`, `env/feat2`, and `testprod` are deploy branches.

## Rules

- Use `git fetch` before making branch decisions.
- Prefer `git rebase` over `git merge`.
- Avoid plain `git pull`; it can create merge commits if configured differently.
- In GitHub PRs, do not use merge commits.
- Use `--force-with-lease` after rebasing a branch that was already pushed.
- Do not use plain `--force`.
- Make sure your working tree is clean before rebasing or recreating branches.

Check before you start:

```sh
git status # make sure you do not have unfinished local file changes
```

Useful one-time setup:

```sh
git config --global pull.rebase true      # make git pull use rebase by default
git config --global rebase.autoStash true # auto-stash local changes during rebase
git config --global fetch.prune true      # remove old remote branch references
```

## GitHub PR Merge Method

When merging a GitHub PR, do not choose `Create a merge commit`.

Use these GitHub merge options:

| PR direction | GitHub merge option |
| ------------ | ------------------- |
| `stage` -> `main` | `Rebase and merge` |
| feature / fix / other branch -> `stage` | `Squash and merge` or `Rebase and merge` |

Use `Squash and merge` when the branch has temporary or work-in-progress commits and the PR should become one clean commit.

Use `Rebase and merge` when the commits are already clean and worth keeping separately.

## After Publish

Use this after production publish.

For the GitHub PR from `stage` to `main`, use `Rebase and merge`, not `Create a merge commit`.

Goal: make `stage` match the latest published `main`.

```sh
git fetch origin --prune                  # get the latest remote branch info

git checkout -B stage origin/main         # recreate local stage from remote main
git push --force-with-lease origin stage  # update remote stage safely
```

What this does:

- Local `stage` becomes exactly the same as `origin/main`.
- Remote `stage` is updated to match local `stage`.
- `--force-with-lease` refuses to push if someone else updated remote `stage` after your last fetch.

Only use this when everything on `stage` has already been published or is safe to discard.

## Before A New Feature Or Fix

Use this before starting a new branch.

Goal: start your work from the latest `stage`.

```sh
git fetch origin --prune          # get the latest remote branch info

git checkout -B stage origin/stage # recreate local stage from remote stage
git checkout -b your-feature       # create and switch to your new branch
```

Push the new branch for the first time:

```sh
git push -u origin your-feature # create the remote branch and track it
```

## Before PR Creation

Use this before opening a PR or after `stage` changes.

For PRs into `stage`, use `Squash and merge` or `Rebase and merge`, not `Create a merge commit`.

Goal: replay your branch on top of the latest `stage`.

```sh
git fetch origin --prune                         # get the latest remote branch info

git checkout your-feature                        # switch to your branch
git rebase origin/stage                          # replay your commits on top of remote stage
git push --force-with-lease origin your-feature  # update your remote branch safely
```

If this is the first push for the branch:

```sh
git push -u origin your-feature # create the remote branch and track it
```

## Resolve Rebase Conflicts

If `git rebase origin/something` runs into conflicts, abort and ask AI to do the rebase.

```sh
git rebase --abort # go back to the state before the failed rebase
```

Then ask AI:

```txt
Rebase my current branch onto origin/something and resolve the conflicts.
```

After AI finishes, review the result with an IDE or Git UI before pushing.

## Deploy To feat1 / feat2 / testprod

Use this when you want to deploy your current branch to a deploy branch.

You do not need to switch to `env/feat1`.

`HEAD:env/feat1` means:

- take my current commit, `HEAD`
- push it to the remote branch named `env/feat1`

Deploy current branch to `feat1`:

```sh
git fetch origin --prune                         # get the latest remote branch info
git push --force-with-lease origin HEAD:env/feat1 # push current commit to remote env/feat1
```

Deploy current branch to other deploy branches:

```sh
git push --force-with-lease origin HEAD:env/feat2    # push current commit to remote env/feat2
git push --force-with-lease origin HEAD:testprod     # push current commit to remote testprod
```

This replaces the old workflow where you had to check out, pull, delete, recreate, and push an env branch locally.

## Update An Existing Feature Branch

Use this when `stage` changed while you were working.

Goal: update your feature branch without creating a merge commit.

```sh
git fetch origin --prune                         # get the latest remote branch info

git checkout your-feature                        # switch to your branch
git rebase origin/stage                          # replay your commits on top of remote stage
git push --force-with-lease origin your-feature  # update your remote branch safely
```

## Refresh Local stage

Use this if your local `stage` is stale or messy.

```sh
git fetch origin --prune          # get the latest remote branch info
git checkout -B stage origin/stage # recreate local stage from remote stage
```

## Refresh Local main

Use this if your local `main` is stale or messy.

```sh
git fetch origin --prune        # get the latest remote branch info
git checkout -B main origin/main # recreate local main from remote main
```

Only do this when you do not have local-only commits on `main`.

## Inspect The History Graph

Use this when you want to see whether the graph is clean.

```sh
git log --oneline --graph --decorate --all --date-order -30 # show recent branch history
```

More detail:

```sh
git log --oneline --graph --decorate --all --date-order --boundary # show a larger graph
```

## Useful Safety Checks

Show what your branch has that `stage` does not:

```sh
git log --oneline origin/stage..HEAD # commits on your branch but not on remote stage
```

Show what files changed in your branch compared with `stage`:

```sh
git diff origin/stage...HEAD # diff from where your branch split from remote stage
```

Show commits on `stage` that are not in your branch:

```sh
git log --oneline HEAD..origin/stage # commits on remote stage that your branch does not have
```

Check which remote branch your branch tracks:

```sh
git branch -vv # show local branches and their tracked remote branches
```

## If Force-With-Lease Fails

Do not switch to `--force`.

It usually means someone else pushed to the same remote branch after your last fetch.

```sh
git fetch origin --prune                                      # refresh remote branch info
git log --oneline --graph --decorate HEAD origin/your-feature # compare your branch with remote
```

Then decide whether to rebase again or coordinate with the person who pushed.

## Avoid

Avoid these in the clean-history workflow:

```sh
git pull                    # may create a merge commit
git merge stage             # creates merge commits in feature branches
git merge main              # creates merge commits in feature branches
git push --force            # can overwrite someone else's work
git reset --hard origin/stage # can delete local work
```

Prefer these instead:

```sh
git fetch origin --prune                 # get the latest remote branch info
git rebase origin/stage                  # replay commits on top of remote stage
git push --force-with-lease              # safer force push
git checkout -B stage origin/stage       # recreate local stage from remote stage
```

## Optional: Clean Up Commits Before PR

Use this only when you want to polish local commit history before review, such as squashing temporary commits or fixing commit messages.

```sh
git fetch origin --prune                         # get the latest remote branch info

git checkout your-feature                        # switch to your branch
git rebase -i origin/stage                       # open interactive rebase
git push --force-with-lease origin your-feature  # update your remote branch safely
```

Common interactive rebase commands:

```txt
pick    keep this commit
reword  keep commit but edit message
squash  combine into previous commit and edit message
fixup   combine into previous commit and discard message
drop    remove commit
```
