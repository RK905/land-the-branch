---
name: land-the-branch
description: Use when work on a feature branch or git worktree is finished and tests pass, and it's time to integrate it. Re-runs the tests, offers merge / pull request / keep, carries out the user's choice, and cleans up only what is safe to remove.
---

# Land the Branch

The code is done. Integrating it is the user's call, and it is the step where work most often gets lost: merged into the wrong base, pushed with failing tests, or deleted along with a worktree. Follow these five steps in order.

## 1. Re-run the tests

Run the full suite on the tree you are about to integrate (`npm test`, `pytest`, `cargo test`, `go test ./...`). An earlier green run doesn't count.

If anything fails, report the failures and stop. Don't show the menu until the suite passes.

## 2. Find out where you are

Run this inside the working tree and keep the values. Later steps change directory. (The names avoid `GIT_DIR`, which git reads as an environment variable.)

```bash
THIS_GIT=$(cd "$(git rev-parse --git-dir)" && pwd -P)
COMMON_GIT=$(cd "$(git rev-parse --git-common-dir)" && pwd -P)
WORKTREE=$(git rev-parse --show-toplevel)
MAIN_ROOT=$(git -C "$COMMON_GIT/.." rev-parse --show-toplevel)
BRANCH=$(git branch --show-current)   # empty = detached HEAD
```

| Situation | Test | Menu |
|---|---|---|
| Normal repo | `THIS_GIT == COMMON_GIT` | Merge / PR / Keep |
| Worktree on a branch | `THIS_GIT != COMMON_GIT`, `BRANCH` set | Merge / PR / Keep |
| Detached worktree (managed by the host tool) | `BRANCH` empty | PR / Keep |

Confirm the base branch. Take it from the plan, the conversation, or the upstream. If you don't know it, ask: "This branched from `<guess>`, right?" Merging into the wrong base is expensive to undo.

## 3. Ask, then wait

```
Done and tests pass. How do you want to land it?

1. Merge into <base> locally
2. Push and open a pull request
3. Keep the branch as it is for now
```

On a detached HEAD, leave out option 1. Don't add other options, and never offer to delete the work. Wait for the user's answer.

## 4. Do what they chose

**Merge locally**

```bash
cd "$MAIN_ROOT"
git checkout <base> && git pull && git merge <branch>
<test command>
```

If the merged result fails its tests, stop and investigate. Leave the branch and worktree alone. Nothing has been pushed, so the merge can still be undone. If it passes, run step 5, then `git branch -d <branch>`.

**Pull request**

```bash
git push -u origin <branch>                 # detached: git push origin HEAD:refs/heads/<new-branch>
```

Open the PR against `<base>` with the forge's CLI (for example `gh pr create`) or the link printed by the push. Follow the repo's PR template, and give the user the URL. Keep the worktree, because review fixes happen there.

**Keep**

Report the branch name and the worktree path. Change nothing.

**Discard (only if the user asks for it in so many words)**

List exactly what will be lost (the branch, its commits from `git log <base>..<branch> --oneline`, and the worktree path) and ask the user to type `discard`. Nothing else counts as confirmation. Then `cd "$MAIN_ROOT"`, run step 5, and `git branch -D <branch>`.

## 5. Clean up the worktree (merge or discard only)

- **Normal repo:** there's nothing to clean up.
- **Worktree under `.worktrees/` or `worktrees/`:** you created it, so remove it. Run this from `$MAIN_ROOT`, never from inside the worktree:
  ```bash
  git worktree remove "$WORKTREE" && git worktree prune
  ```
- **Any other worktree:** it belongs to the host tool or the user. Leave it, or use the platform's workspace-exit tool if it has one.

If `git worktree remove` refuses because of modified or untracked files, those files exist nowhere else. Don't use `--force`. Show `git -C "$WORKTREE" status --porcelain -uall` and ask whether to commit them, move them to the main checkout, or delete them. Do what the user picks, then remove the worktree.

## Rules

- Tests must pass on the tree being integrated, and again after a local merge.
- The user decides how the work lands. Show the menu and wait.
- Never discard work unless the user explicitly asks and then types `discard`.
- Never use `--force`, whether for worktree removal or for a rejected push. A rejected push means the remote moved, so investigate it. Force only if the user explicitly asks.
- Keep the worktree for PRs and for kept branches. Only remove worktrees you created.
