---
name: scry
description: Make work correct against a project's scattered sources without the owner asking for review after review. Builds a requirement ledger from every source before the work, then runs fresh read-only reviewers in parallel (source facts, requirement coverage, consistency, ripple, plus one per extra angle; fewer reviewers when the project sizes reviews by risk) in one full round. After the fixes, one fresh reviewer checks only the fixes. Stops when no blocker is open, at most 3 rounds without the owner's word. Use when user types /scry, at the plan gate (before asking for plan approval, or before starting when none is needed) and the result gate (before calling work done) of any task, or when told to "review again" / "self-review N times".
trigger: /scry
---

# /scry

One agent re-reading its own work in its own context keeps missing the same things: it reads what it meant, not what it wrote. This skill gets accuracy from **fresh eyes** and **written sources**, not from more passes. One full round looks at everything; after that, only the fixes are read again.

Four kinds of miss, four fixes:

| Miss | Fix in this skill |
|---|---|
| Fact wrong vs source (id, name, number, quote) | `source` reviewer checks each claim at the source, with a quote |
| Requirement missed (a rule the agent never opened) | Ledger built **before** the work, `coverage` reviewer checks it |
| Self-contradiction, a later fix broke an earlier part | `consistency` reviewer reads the whole result fresh; `fix-check` reviewer reads the fixes |
| Follow-up file not updated (translation, docs, tests) | `ripple` reviewer follows every link to its end in one sweep |

## Arguments

- none: review the current task's result (working-tree diff plus any files the task produced).
- `ledger`: run steps 0 and 1 only (use at the start of a task).
- `<path or ref>`: review that scope (file, folder, `main...HEAD`, PR number). A plan file works too: use it at the plan gate, before asking for approval or, when no approval is needed, before starting. For a plan, reviewers check what it claims and relies on (routes, fields, permissions, file paths) at the source; `ripple` checks the plan lists every follow-up file.

## Step 0: load the project's sources and rules

Always read the rules first, then the sources file:
- **Rules:** user-global `~/.claude/CLAUDE.md`, repo `CLAUDE.md` and nested ones for the touched folders, `AGENTS.md`. A rule there (min rounds, branch rules, ask-before actions, formatting) overrides the defaults in this skill and goes into the ledger when it applies to the task.
- **Sources file:** `.claude/review-sources.md` in the repo root. Format: `review-sources.template.md` next to this file.

No sources file:
1. Draft one from the rules above plus `README.md`, `CONTRIBUTING.md`, `docs/` (guides, ADRs, specs) and `git log`. Fill each section from:
   - **Min rounds:** a number in the rules; else write `1 (default, not set by the project)`.
   - **Sources:** every place a rule or fact for this repo lives, ranked. The owner's request and user-global rules rank first; dated specs and plans are history unless the rules say they are current.
   - **Conflict rule** (a paragraph under Sources): what the rules say to do when sources disagree; else "flag to owner, keep the safest reversible choice".
   - **Checks:** commands the rules name (test, lint, docs checks). A UI area gets the command the agent runs to see the screen (a simulator or browser script) when one exists. An area with no tool at all gets a `manual: <what to look at>` row, as do install, deploy and release steps (see Rules).
   - **Ripple map:** pairs the rules name ("update X with Y"), translation pairs, and files that `git log --name-only` shows changing together often.
   - **Extra angles:** every angle the rules ask reviews to cover that the four built-in reviewers do not (for example edge cases, API and data, other open work). None named: use the template's three.
2. Save the draft to the session scratchpad. Ask the owner whether to save it into the repo, in the same message as the Step 1 questions. **Never write it into the repo without a yes.** Once saved it is shared project truth and gets committed with the work.
3. Do not wait for the answer: use the draft for this run.

## Step 1: requirement ledger (before the work)

Best run at the start of the task. If the work is already done, run it now anyway, from the task description, not from the result. A ledger that a calling skill already built is used as is.

1. From the task (ticket, request, spec) write a `Touches:` line at the top of the ledger: features, screens, APIs, files, commands, terms. Under it write two more lines:
   - `Changed facts:` each rule, behaviour, status or name this task changes, **or follows because a decision elsewhere already changed it**: old, new, and the source that says so. Name the decision itself (e.g. "ADR 12: one login per child, was one per family"), not only the list of files someone found stale. `ripple` starts from this line; a fact missing here can be missed for good.
   - `In scope:` only when the task is to fix stale text: the places to fix. Default: every place that states one of the changed facts, unless the owner narrowed it.
2. For each source in review-sources that could hold a rule about those, open it and search. Do not skip a source because you "know" what it says.
3. Then look outside the listed sources:
   - **Platform and environment:** what the OS, runtime, tool versions, other apps, or the user's own config do with what the task touches (a hotkey the OS already uses, an API missing in the pinned version).
   - **Other open work:** open branches, PRs and worktrees that touch the same files or facts (`git branch -a`, `git worktree list`, `gh pr list` when the repo has a remote).
4. Write one row per requirement, including follow-up files from the ripple map (so `coverage` can check them):

   ```
   | id | requirement | source (path + heading or symbol, line as a hint / URL + section) | quote | status |
   ```

   Cite a heading or symbol with the line: the work may edit the file and move the line.

   `status`:
   - `ok`: quoted from the source. The quote is a pointer for reviewers, not proof: they re-open the live source.
   - `inferred`: no source says it; it comes from precedent or judgment. Say from what. The owner can overrule it.
   - `unverified`: source not reachable. Say why, e.g. "Drive doc opened in Chrome returned access denied".
   - `conflict`: two sources disagree. Name both. If the owner already settled the case (marked in review-sources, or decided in this session), apply that and note it as settled. Otherwise flag it to the owner and, until the owner decides, follow the conflict rule in review-sources; else keep the safest reversible choice.
5. Save as `ledger-<task-slug>.md` (slug: 2-5 lowercase words from the task, joined by `-`) in the session scratchpad; with no scratchpad, in a temp dir outside the repo. Never into the repo unless the owner asks.
6. Unless the calling skill says where open rows go, tell the owner, in one message, the row count and every unsettled `conflict`, `unverified` and `inferred` row that could change the work. Wait for an answer only where it changes the work; for the rest, state the assumption you will use and go on.

## Step 2: the full round (round 1, after the work or on a plan)

**Size.** Look for a **Review size** section in review-sources (or in the project rules). It says how many reviewers each gate gets and which angles each one takes. Pick the size from the task, in doubt the larger one, and name it in the report. No such section: one reviewer per angle, at both gates. A gate with no reviewer still runs Step 3.1 (checks).

Dispatch the four angles (`source`, `coverage`, `consistency`, `ripple`) and the extra angles **in parallel, in one message**, as `scry-reviewer` subagents (no such agent type: `general-purpose`). Each prompt = the matching file in `reviewers/` + `reviewers/_output.md` + this context block (all paths absolute). A reviewer with several angles gets all their files, `_output.md` and the context block once, and works through the angles one by one: its `CHECKED` has a line for each angle.

```
Gate: <plan | result>
Scope: <files / diff command / ref>
Ledger: <absolute path>
Review sources: <absolute path to .claude/review-sources.md, or the draft path>
Round: <n>, <full | fix check>
Base: <the state before the task: a commit, or "the repo as it is now" for a plan>
Already rejected findings (do not repeat unless you have new evidence): <list or none>
Owner decisions and open owner items (do not raise again): <list or none>
Task rules: <rules from a skill that calls scry, or none>
Live sources: <how reviewers open each source in review-sources: a browser tab of their own for Drive or web docs, read calls for trackers>
```

**Task rules.** A skill that runs scry on its own output (for example a report skill) may set its own sources, checks, follow-up rule, reviewer model and how its per-line verdicts map onto `_output.md` (e.g. a wrong line = `blocker`, a line that cannot be checked = UNREACHABLE). Pass them in `Task rules`; for that task they win over review-sources. Output always stays in the `_output.md` format.

If review-sources has an **Extra angles** section, each angle is reviewed with `reviewers/angle.md` + `reviewers/_output.md` + the context block + `Angle: <the angle's line>`.

Give them **only** that (after a fix pass, also the two fields named in Step 4). Never pass your reasoning, your summary of the work, or "I think X is fine": that anchors them on your reading, which is the thing being checked.

Read-only never means "no live sources": the context block must leave the reviewers free to read every source in review-sources the way it says (a browser tab of their own for Drive or web docs, read calls for trackers). Only Task rules may narrow how, never to nothing.

Reviewers are read-only. They must not edit, commit, push or post.

## Step 3: verify, fix, check

Wait until every reviewer of the round has reported, so nobody reads a file while it changes. Then:

1. **Run the project's checks** from review-sources for the touched areas. Read the output to the end. A failed check is a `blocker`, also when it failed before this work. A check that can run is run; one left unrun goes in the report with the reason, and "no time" is not a reason. For a plan, nothing is built yet: the checks are read-only tries of what the plan relies on (the route, field, command, file or permission exists and behaves as the plan says).
2. **Verify each finding at its source yourself.** Reviewers are wrong sometimes. Invalid → add to the rejected list with the reason and the quote that disproves it. Valid `blocker` or `minor` → fix. `follow-up` → the follow-up list in the report, not fixed.
3. **Save a copy before you fix:** the scope plus every other file you are about to edit, into the scratchpad (`before-fix-<n>/`). Note the files the fix creates. The diff against this copy is the fix diff. It needs no commit, and works for plans and drafts.
4. **Fix everything in one pass:**
   - A finding is one example of its fault. Search for every other place with the same fault and fix them together.
   - Make the smallest fix. Prefer deleting, or pointing to the source, over adding a sentence.
   - Open the source of any new id, number, name or reason before you write it. New sentences are where fixes go wrong.
5. **Run the checks again** for every area a fix touched (a UI check included: a fix only covered by tests is not checked on screen). A failure is a `blocker`: fix it now, in the same pass. Still failing after two tries: leave it as an open `blocker` for the owner, with both tries.

## Step 4: check the fixes, then stop

- **A fix check is due** when the last pass fixed a `blocker` (from a reviewer or a check), or when any fix added a fact, id, number or reason. Not due: go to Stop.
- **Fix check:** one fresh `scry-reviewer` subagent (else `general-purpose`) with `reviewers/fix-check.md` + `reviewers/_output.md` + the context block + `Findings fixed:` + `Fix diff:`. What it finds goes through Step 3 again, and the same rule says whether another fix check is due.
- **Full round instead** when a fix changed the approach or added behaviour nobody has reviewed.
- **Stop** when all of these hold: no `blocker` is open except ones only the owner can clear, the checks pass (or their failure is such an open item), no fix check or full round is due, and the project's minimum is met. `minor` and `follow-up` findings never cause a round by themselves.
- **Limit: 3 rounds**, full rounds and fix checks counted together, or the project's minimum if that is higher. If a blocker is open, or a fix check or full round is still due, after the last round: fix the clear ones, report them (and any new approach) as "fixed, not re-read", list the rest as open, and ask the owner whether to go on. Each further round is the owner's call.
- **Project rules:** until a project's minimum is met, every round is the kind the project describes, even when nothing is open. When that is a full round, it replaces the fix check: its reviewers also get `Findings fixed:` and `Fix diff:`. A rule that says "until clean" also stops at the limit: the open blockers become owner items.
- A finding only the owner can clear (decision, access, permission) is listed as open. It does not cause a round, and the report says "stopped, <x> open for owner", not "clean".

## Step 5: report

```
Size: <size and why, or "one per angle (project sets no size)">
Review: <n> rounds (<f> full, <c> fix checks), clean  | or: stopped, <x> open for owner  | or: stopped at the limit, <x> open, <y> fixed but not re-read, owner asked
Round 1 (full): <reviewers ran>; found <n>: <short list>; fixed <n>; rejected <n> (<why>)
Round 2 (fix check): ...
Checks: <command> -> <result>   (one line each; "not run: <why>" for any skipped)
Unverified: <item> - <why>
Open for owner: <item> - <what decision is needed>
Follow-up (wrong before this task, not fixed): <place> - <what is wrong>
```

Never say "no issues" for something not checked. A check that did not run is reported as not run, never as passed.

## Rules

- No round commits, pushes, posts or sends anything outside the repo. Ask-before rules of the project and the user still hold.
- The work itself may edit `.claude/review-sources.md` when the task adds a source, check or ripple pair (a project rule may require it). Reviewers never edit it. A finding about it is fixed in Step 3 only when that file is part of the task; otherwise it is suggested at the end and the owner decides.
- Checks never include install, deploy, release, publish, or any command that writes outside the repo or a temp dir (live config, shared services). Such a step is a `manual` check for the owner. A UI check that only builds and runs the app on a local simulator or browser to see the screen is not one of these: it is a check the agent runs.
- Reviewers are told they are read-only. The `scry-reviewer` agent type also blocks the edit tools and the separate write tools of Drive and Figma; Bash, Chrome and tools that read and write in one (Plane) are held by the prompt only, and with `general-purpose` everything is. Keep their prompts to the files in `reviewers/` plus the context block (and, after a fix pass, the two extra fields).
- Cost: several subagents in a full round is the point; do not merge the reviewers of a full round beyond what the project's Review size allows. A fix check is one reviewer by design.
