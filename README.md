# my-grimoire

Personal collection of Claude Code skills — version-controlled so they're auditable, portable, and shareable.

## What are skills?

Skills are markdown files that extend Claude Code's behavior. Drop a skill into `~/.claude/skills/<name>/SKILL.md` and invoke it with `/<name>` in any Claude Code session.

## Install a skill

```bash
# Copy a skill
cp -r skills/carve ~/.claude/skills/carve

# Or symlink (keeps in sync with this repo)
ln -s $(pwd)/skills/carve ~/.claude/skills/carve
```

## Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| [carve](skills/carve/SKILL.md) | `/carve` | Carve a dirty working tree into clean, atomic, feature-separated commits. Shows all groups at once for parallel review. `ship` also pushes, opens a PR, merges it, deletes the remote branch, then removes the local worktree and branch (only if the PR is merged and the worktree is clean; never forced). |
| [conjure](skills/conjure/SKILL.md) | `/conjure` | Start a feature in one command: isolated worktree (`superpowers:using-git-worktrees`), then `superpowers:brainstorming`. New worktrees clone `node_modules` / `target` from the main checkout (`cp -c`, APFS) so installs and builds are not repeated. |
| [scry](skills/scry/SKILL.md) | `/scry` | Review with fresh eyes: a requirement ledger from every source before the work, one full round of parallel reviewers (source facts, coverage, consistency, ripple, plus one per extra angle; fewer when the project sizes reviews by risk) after it, then one fresh reviewer that checks only the fixes. Wording fixes alone cause no new round; at most 3 rounds without the owner's word. Each repo lists its sources, checks and follow-up files in `.claude/review-sources.md`. |
| [phylactery](skills/phylactery/SKILL.md) | `/phylactery` | Save the state of a task to a short note in a knowledge vault, then clear and pick it up again from the note with `/phylactery <task>`. Keeps sessions short. Never commits or posts. |
