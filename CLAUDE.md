# harness

Notes on how AI agents that write code should be arranged around it.

## Checks

The git pre-commit hook, `.githooks/pre-commit`, which `task setup` turns on, runs `task pre-commit`. That task refuses to run while the working tree has unstaged changes or untracked files, so commit with `git add -A && git commit -m "…"`.

Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix`, `fix:check`, `lint`, `analyze`, `test:unit`, `test:all` | Nothing yet: the repository holds only documents |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, then `git add -A`; the hook and `task pool:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI |

Parallel agent sessions each work in a slot of the worktree pool (`task pool:start`; see `~/projects/go/pool-worktrees/README.md`), configured by `.config/pool-worktrees.toml`. A slot is at `~/pool-worktrees/claude/harness/slot-NN`, so a path to anything outside the repository must not be relative.

@~/projects/go/pool-worktrees/AGENT.md
