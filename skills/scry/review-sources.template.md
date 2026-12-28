# Review sources

Read by the `scry` skill. Keep it short: where truth lives, how to check, what changes together.

## Min rounds

1 (default, not set by the project)

## Review size

Optional: leave this section out and every full round has one reviewer per angle, at both gates.

| Size | When | Plan | Result |
|---|---|---|---|
| Small | `<e.g. wording, one-place fix>` | none | 1 reviewer, all angles |
| Normal | everything else | 2 reviewers: `<angles of A>`; `<angles of B>` | same |
| Risky | `<e.g. API contract, migration, sign-in, release>` | 1 per angle | 1 per angle |

## Sources (highest rank first)

When two sources disagree: say what the agent does until the owner decides (for example: the higher one wins, or keep the safest reversible choice). Every conflict the owner has not already settled is flagged to the owner either way.

| # | Source | Holds | Where | How to read |
|---|---|---|---|---|
| 1 | Owner's request in the session | what this task must do | chat | read it again |
| 2 | User-global and repo rules | how work is done here | `~/.claude/CLAUDE.md`, `CLAUDE.md`, `AGENTS.md` | file |
| 3 | Approved decision, or a spec the rules call current | business rules | `docs/decisions/` | file |
| 4 | Ticket + comments | task scope, accepted changes | tracker URL pattern | MCP / `gh` |
| 5 | Code | actual behaviour | `src/` | file, `grep` |

Dated specs and plans are history unless a rule says they are current.

## Checks

| Area | Command |
|---|---|
| all | `<lint>` |
| all | `<test>` |
| runtime UI | `<command the agent runs to see the screen, e.g. a simulator or browser script>`; again after every fix to that screen. `manual: <what the owner looks at>` only when no tool exists |

Never list install, deploy or release commands, or anything that writes outside the repo or a temp dir, as a command: give such a step a `manual:` row instead. A UI script that runs the app on a local simulator or browser to see the screen is allowed.

## Ripple map

| When this changes | Also update |
|---|---|
| `docs/**/*.md` | translation copy, if any |
| public behaviour | README, examples |

## Extra angles

One angle per line, added to the four built-in ones.

- edge cases: empty, repeated, offline, changed by someone else meanwhile
- API and data: request and response shapes, field names, null and absent values, error codes
- other open work: open branches, PRs and worktrees that touch the same files or facts
