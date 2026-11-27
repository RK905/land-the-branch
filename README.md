# land-the-branch

An agent skill for the last step of a feature: re-run the tests, ask how to integrate the work, do exactly that, and clean up without losing anything.

Works with Claude Code and any agent harness that loads `SKILL.md` skills.

## Why

Coding agents finish a feature and then improvise the last mile. That's where the expensive mistakes happen:

- **Merging on stale results.** "Tests passed earlier" isn't the same as passing on the tree being merged.
- **Deciding for you.** The agent merges into `main` when you wanted a PR, or into the wrong base branch.
- **Destroying work.** It deletes a worktree that still holds uncommitted notes, force-pushes over a remote that moved, or "tidies up" a workspace it doesn't own.

This skill makes integration a short, predictable routine. You pick the outcome, and the agent handles the git work safely.

## How it works

```
  feature done
       │
       ▼
  1. Re-run tests ──── failing? → report and stop
       │
       ▼
  2. Detect setup ──── normal repo / worktree / detached HEAD · confirm base branch
       │
       ▼
  3. Ask, then wait ── 1. merge locally  2. push + PR  3. keep as-is
       │
       ▼
  4. Execute ───────── merge → re-test merged result · PR → share URL · keep → no-op
       │
       ▼
  5. Clean up ──────── only worktrees it created, never --force
```

Discarding work isn't on the menu. It happens only when you ask for it and then type `discard` to confirm.

## Install

**Claude Code (personal, all projects):**

```bash
git clone https://github.com/RK905/land-the-branch /tmp/ltb
cp -r /tmp/ltb/skills/land-the-branch ~/.claude/skills/
```

**One project only:** copy `skills/land-the-branch` into `<project>/.claude/skills/`.

**Other harnesses:** point your agent at `skills/land-the-branch/SKILL.md`. Codex, Cursor, Gemini CLI, and others can load it as an instruction file or rule.

## Usage

The skill triggers on its own when the agent finishes implementation work on a branch. You can also call it directly:

```
/land-the-branch
```

| Input | What it is | Example |
|---|---|---|
| `base` | Branch to merge into or open the PR against (asked for if unknown) | `main`, `develop` |
| `choice` | How to land the work, if you already know (optional) | `pr` |
| `test command` | How to run the suite, if it isn't obvious from the project (optional) | `pnpm test` |

**Example session:**

```
Agent: Ran pytest. 142 passed.
       You're in worktree .worktrees/csv-import on branch csv-import, which branched from main.

       Done and tests pass. How do you want to land it?
       1. Merge into main locally
       2. Push and open a pull request
       3. Keep the branch as it is for now

You:   2

Agent: Pushed csv-import and opened https://github.com/acme/app/pull/87 against main.
       The worktree stays at .worktrees/csv-import for review fixes.
```

## Tips

- Tell the agent the base branch up front if it isn't `main`. That saves a question.
- Create worktrees under `.worktrees/` if you want the agent to clean them up after a merge. It leaves other worktrees alone.
- It pairs well with [proof-before-done](https://github.com/RK905/proof-before-done) (verify before claiming done) and [fresh-eyes-review](https://github.com/RK905/fresh-eyes-review) (review before landing).

## Credits

Based on the `finishing-a-development-branch` skill from [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, licensed under MIT. See [NOTICE](NOTICE) for what changed.

## License

MIT. See [LICENSE](LICENSE).
