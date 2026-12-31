---
name: phylactery
description: Save the state of the current task to a knowledge vault so the next session starts from a short note instead of a long chat, then tell the user to type /clear. Also picks a task up again from its note. Use when the user types /phylactery, says "handoff", "save progress", "wrap up this task", or "continue <task>" from a note, and when a task is done and the next one is a different topic.
trigger: /phylactery
---

# /phylactery

Named after the vessel that keeps a soul safe: `/clear` ends the session, the note brings the task back.

A long session costs more with every turn, because each turn reads the whole chat again. Save what matters in a file, clear, start small.

**Vault:** the folder named in the project's memory or rules (for emsv3-mobile: `~/Projects/dotb/bba-knowledge`). None named: ask where to save, once.

## `/phylactery` (save)

1. Check the real state first, do not write from memory: `git status -sb`, `git log --oneline -5`, open PR, running background jobs.
2. Write `Handoff/<task-slug>.md`. A note for this task exists, there or in `Handoff/archive/`: read it and update it, never start a second one (archived: move it back first, see step 4). At most 60 lines:

   ```
   ---
   task: <title>
   ticket: <id or none>
   branch: <branch>
   worktree: <absolute path>
   state: <in progress | waiting for <who> | done>
   updated: <yyyy-mm-dd hh:mm>
   ---
   ## Goal
   ## Done (with proof: commit, PR, check result)
   ## Open (and what each point waits for)
   ## Decisions (what, who decided, why)
   ## Files that matter
   ## Next step (the one first thing to do)
   ## Do not repeat (what was tried and failed)
   ```

3. Behaviour of a feature changed: update its page in `Features/`, with the new commit and date. The repo docs stay the source and are updated by the task itself.
4. Update the task's line in `Handoff/README.md`: `- [[<task-slug>]] - <state>, <next step in a few words>`. Read that file again right before the edit: other sessions write to it too.
   - **Task done** (state `done`: the work is merged or delivered, and only leftovers remain; a task in progress or waiting for a merge or an answer it needs stays in `Handoff/`): remove the line there and add one to `Handoff/shipped.md` instead, or update the one it has (what, PR, date; history only). Then move the note, and extra files only it uses, to `Handoff/archive/` (create it if missing). Never delete a note or overwrite one there: same name there, merge the two.
   - **Leftovers** (a review by a native reader, a try on a real device, an answer or API it can do without): one line each in `Handoff/leftovers.md`, under who must act, with the PR or note it comes from. Create the file if missing, look for the line first, delete it when it is done. A leftover that is a piece of work of its own gets its own note and a line in `Handoff/README.md`.
   - **Work goes on after that:** move the note and its extra files back to `Handoff/` and add its line to `Handoff/README.md` again.
   - After either move, fix links that spell out the path (vault pages, project memory). `[[<task-slug>]]` links keep working.
5. A background job still running, or uncommitted work: say so, and say what a clear would lose.
6. End with: note saved at `<path>`, then "Type `/clear`, then: `/phylactery <task-slug>`" (task done: only "Type `/clear`"). Only the user can clear.

## `/phylactery <task-slug>` (pick up)

1. Read that note (not in `Handoff/`: look in `Handoff/archive/`, and move it back, as in save step 4, only when work on it goes on), then the `Features/` pages it names. Nothing else yet.
2. Check that it is still true: branch, last commit, PR state. The note is older than the code: the code wins.
3. Say in two or three lines where the task stands and the next step, then go on with it.
4. Before planning, read in the main session only the files you will change, in parts when they are long. Send long lookups whose raw text you will not need again (web pages, long specs, other features) to one subagent that returns conclusions with `file:line`. Small lookups: do them yourself.
5. After the plan is approved, save it to a file, name that file in the note, and suggest `/clear` before coding.

## Rules

- No passwords, tokens or personal data in the vault.
- A saved approval is history, not permission: commit, push, post and send need the user's word again in the new session.
- This skill never commits, pushes or posts.
- The vault is for quick lookup. Live sources (repo docs, tickets, specs) win; fix the page when they differ.
