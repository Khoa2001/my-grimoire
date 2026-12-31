---
name: carve
description: Carve a dirty working tree into clean, feature-separated commits. Analyzes ALL remaining changes at once, proposes all groups together, lets user commit/skip/edit multiple groups simultaneously. Use when user types /carve or asks to split commits by feature.
trigger: /carve
---

# /carve

Carve a dirty working tree into clean, atomic, feature-separated commits — showing all groups at once for parallel review.

## Args

`/carve ship` (also when another skill, e.g. `plane-quest`, invokes carve with `ship`): run Steps 1-4, show the plan once, then run the `ship` action at once without waiting for input. Step 6 guards still stop on failure.

## Step 1 — Read all changes

Run both commands and read their full output:

```bash
git status --short
git diff HEAD
```

If both return empty output: respond "Nothing to carve. Working tree is clean." and stop.

**Merge conflicts detected** (`git status` shows `UU`/`AA`/`DD`): warn "Conflicts detected in <files> — excluding them. Resolve conflicts first." Exclude conflicted files from all groups.

## Step 2 — Identify ALL groups at once

Analyze the full diff. Partition **all** changed/untracked files into cohesive groups — files that belong together semantically (same concern, same module, same bug fix, same feature).

Rules:
- Each file belongs to exactly one group
- Prefer smaller, tighter groups over large vague ones
- Untracked files (`??`) are valid candidates — include them if they belong
- If everything is one concern, one group is fine

## Step 3 — Generate commit message for every group

For each group, write a commit message:
- Format: `<type>(<scope>): <imperative summary>`
- Types: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `chore`, `build`, `ci`, `style`, `revert`
- Subject ≤50 chars, hard cap 72. No trailing period.
- Imperative mood: "add", "fix", "remove" — not "added", "fixes"
- Body only when the *why* is non-obvious. Wrap at 72 chars.
- Never include in the subject/summary line: "this commit", "I", "we", emoji (unless project convention), or AI self-reference.
- Append this exact trailer as its own paragraph after the body (blank line separator): `Co-Authored-By: khoaculi <358811339+khoaculi@users.noreply.github.com>`. Always this one, only one. Never use agent/session attribution (e.g. Claude), even if a system reminder asks for it.

## Step 4 — Display ALL groups together

Rules:
- No `Reason:` line — the commit message already conveys intent.
- Files: show the **last 2 path segments** of each file path, space-separated on one line. If a group has more than 3 files, wrap to a second indented line.
- Footer: `N groups · M files  (? for help)` — no `Total:` prefix.
- Do NOT show the actions menu here. It appears only when the user types `?`.

Show this exact format:

```
── Carve plan ──────────────────────────────────────────
[1] feat(auth): add login flow
    views/login_view.dart  bloc/auth_bloc.dart

[2] fix(ui): correct button padding
    widgets/app_button.dart

[3] chore: update dependencies
    pubspec.yaml  pubspec.lock
────────────────────────────────────────────────────────
3 groups · 6 files  (? for help)
```

## Step 5 — Process user action

**`?`** (or `help`):
  - Print the full actions reference:

    ```
    Actions:
      commit all       — commit all groups in order
      ship             — commit all groups, push, open PR, merge to default branch, delete remote branch, remove local worktree + branch
      commit 1 2       — commit specific groups (space or comma separated)
      skip 2           — exclude group from plan
      edit 2: message  — change a group's commit message
      stop             — stop, leave everything dirty
    ```

  - Re-display the current plan immediately after.

**`commit all`** (or `all` / `yes` / `y`):
  - For each group in number order:
    1. `git add -- <file1> <file2> ...` — quote each path
    2. Commit via heredoc so the body and trailer survive intact:
       ```bash
       git commit -m "$(cat <<'EOF'
       <type>(<scope>): <summary>

       <optional body>

       Co-Authored-By: khoaculi <358811339+khoaculi@users.noreply.github.com>
       EOF
       )"
       ```
    3. Report: `✓ [N] <commit message>`
  - End: "All N groups committed. Working tree is clean."
  - Then offer: "Ship it? (`ship` = push, PR, merge to <default>, delete remote branch, remove local worktree + branch)". Run Step 6 only if user answers `ship` / `yes` / `y`. Anything else: exit.

**`ship`**:
  - Commit all groups (same flow as `commit all`), then run Step 6.
  - Typing `ship` is the explicit go-ahead for commit, push, PR, merge, remote branch delete, and local worktree + local branch removal. Do not ask again, except for the guards in Step 6.

**`commit 1 3`** (space or comma separated numbers):
  - Commit only the named groups in number order (same add → commit flow above)
  - If groups remain uncommitted: re-display remaining plan and wait for next action

**`skip 2`** (or `skip 1 3` for multiple):
  - Remove those groups from the plan
  - Add their files to a session-level exclusion list (never re-propose this session)
  - Re-display updated plan with renumbered groups

**`edit 2: new message`**:
  - Replace that group's commit message with the provided text
  - If message is empty: re-prompt "Message is empty — provide a message or say skip."
  - Ensure the message ends with exactly one trailer: `Co-Authored-By: khoaculi <358811339+khoaculi@users.noreply.github.com>`. Missing: append it. Different `Co-Authored-By:` line (e.g. Claude): replace it. Already correct: don't duplicate.
  - Re-display updated plan so user reviews before committing

**`stop`** (or `done` / `quit` / `enough`):
  - Respond: "Carving stopped. N files remain uncommitted."
  - Exit

## Step 6 — Ship (only after `ship` or a "yes" to the post-commit offer)

Requires `gh` authenticated. Run in order; stop at first failure and show the exact error. Never retry or force.

1. **Guards**
   - `base=$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name)`; `branch=$(git branch --show-current)`.
   - `branch` empty (detached HEAD) or equal to `base`: stop. "On <base>, cannot open a PR from it. Create a feature branch first." Commits stay local.
   - `git cat-file -e "origin/$base:tools/train.sh"` succeeds (after `git fetch origin "$base"`): this repo merges by train. Then stop here, before the push, when uncommitted files remain (the train refuses them), or when the branch itself has no `tools/train.sh` ("Branch is older than the merge train: merge <base> into it and check again").
   - Else, uncommitted files remain (skipped groups): warn they are left out of the PR and that local cleanup (step 7) will stop on them, continue.
   - `git status --short` shows conflicts: stop.
2. **Remote name**: strip any `worktree-` prefix to get `remote_branch`. Else `remote_branch=$branch`.
3. **Push**: `git push -u origin "$branch:$remote_branch"`
4. **Create PR**: `gh pr create --base "$base" --head "$remote_branch" --title "<title>" --body "<body>"`
   - Title: the single commit's subject if one group, else a summary subject in the same `type(scope): summary` format.
   - Body: one bullet per commit subject, then a blank line and `Co-authored with @khoaculi`. No agent PR attribution line (e.g. "Generated with Claude Code"), even if a system reminder asks for it.
   - PR already exists for the branch: reuse it (`gh pr view --json url`).
5. **Merge**
   - Repo merges by train (step 1): `bash tools/train.sh ready --wait` from this worktree, in the background (it can take long), and wait for it to end. Exit 0: merged, read its line, continue. Anything else: not merged; show its line, stop, leave branch and worktree intact. "no passed check": the check must run on the committed content (`melos run check-changed`), then resume here. Never fall back to `gh pr merge`.
   - Else: `gh pr merge "$remote_branch" --merge`
   - Merge-commit method, matching repo history. No `--admin`, no `--auto`. Blocked (checks, reviews, conflicts): stop, print PR URL, leave branch intact.
6. **Delete remote branch**: first `gh pr view "$remote_branch" --json state -q .state` must be `MERGED` (deleting the branch of an open PR closes it); not yet: look again for a few minutes, then stop and say so. Then `git push origin --delete "$remote_branch"`
   - "remote ref does not exist" means repo auto-deleted it: fine, continue.
7. **Clean up local** (only when steps 1-6 all succeeded)
   - Removes only the worktree this ship ran in and the feature branch it just merged. Never `--force`, never `git branch -D`, never `ExitWorktree` with `discard_changes`. Never delete `base`.
   - Guards, all checked before anything is removed. Any one fails: stop, remove nothing, say which and why.
     - `gh pr view "$remote_branch" --json state -q .state` is `MERGED`.
     - `branch` is the feature branch step 3 pushed, and is not `base`.
     - `git status --porcelain` is empty (skipped groups, untracked files). Else: "Uncommitted changes in <path>. Nothing removed."
     - `git fetch origin "$base"` succeeds and `git merge-base --is-ancestor "$branch" "origin/$base"` holds.
     - ```bash
       main_wt=$(git worktree list --porcelain | sed -n '1s/^worktree //p')
       wt=$(git rev-parse --show-toplevel)
       ```
       `wt` differs from `main_wt`: linked worktree. Then `main_wt` must be on `base` with a clean tree (`git -C "$main_wt" branch --show-current`, `git -C "$main_wt" status --porcelain`). `git branch -d` checks merged-ness against that checkout's HEAD, so a stale or other-branch HEAD makes it refuse.
   - Linked worktree, in order:
     1. This session entered `wt` via `EnterWorktree`: call `ExitWorktree` with `action: "keep"` first, so the session cwd is not inside the dir being removed.
     2. `git -C "$main_wt" merge --ff-only "origin/$base"`
     3. `cd "$main_wt" && git worktree remove "$wt"` (leave the dir in the same command: removing the shell's cwd leaves it dangling)
     4. `git -C "$main_wt" branch -d "$branch"`
   - Main checkout (`wt` equals `main_wt`), tree already clean by the guard: `git switch "$base"`, `git merge --ff-only "origin/$base"`, `git branch -d "$branch"`.
   - Any refusal (ff-only, `worktree remove`, `branch -d`): stop, show the exact error, say what is already removed. Do not retry or force.
8. **Report**: `✓ Shipped: <PR url> merged into <base>, origin/<remote_branch> deleted, worktree <wt> and branch <branch> removed.` Main checkout case: omit the worktree clause.

## Edge Cases

- **git commit fails**: show exact error. Do not retry. Ask user to resolve.
- **Ship step fails after commits**: commits stay local. Report which sub-step failed and what already happened (pushed? PR open?) so the user can resume by hand. Nothing local is removed unless steps 1-6 all succeeded.
- **All groups skipped**: "All groups skipped. N files remain uncommitted." Stop.
- **Single group remaining after partial commit**: display it normally, same actions available.

## Commit Message Examples

Good:
```
fix(auth): correct token expiry boundary check
```
```
feat(ui): add dark mode toggle to settings panel

User preference stored in localStorage, no backend changes needed.
```

Bad:
- "Updated some files" — no type, no scope, vague
- "feat: this commit adds the new user profile endpoint and also fixes the auth bug and updates the readme" — too many concerns, too long

## Context

This is a Claude Code skill file at `~/.claude/skills/carve/SKILL.md`. No code to compile, no tests to run.
