---
name: scry
description: Make work correct against a project's scattered sources without the owner asking for review after review. Builds a requirement ledger from every source before the work, then runs fresh read-only reviewers in parallel (source facts, requirement coverage, consistency, ripple, plus one per extra angle) and loops fix-and-review until one full round is clean (no new high or medium finding). Use when user types /scry, at the plan gate (before asking for plan approval, or before starting when none is needed) and the result gate (before calling work done) of any task, or when told to "review again" / "self-review N times".
trigger: /scry
---

# /scry

One agent re-reading its own work in its own context keeps missing the same things: it reads what it meant, not what it wrote. This skill gets accuracy from **fresh eyes** and **written sources**, not from more passes by the same reader.

Four kinds of miss, four fixes:

| Miss | Fix in this skill |
|---|---|
| Fact wrong vs source (id, name, number, quote) | `source` reviewer checks each claim at the source, with a quote |
| Requirement missed (a rule the agent never opened) | Ledger built **before** the work, `coverage` reviewer checks it |
| Self-contradiction, a later fix broke an earlier part | `consistency` reviewer reads the whole result fresh, every round |
| Follow-up file not updated (translation, docs, tests) | `ripple` reviewer walks the project's ripple map and greps |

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
   - **Min rounds:** a number in the rules; else write `2 (default, not set by the project)`.
   - **Sources:** every place a rule or fact for this repo lives, ranked. The owner's request and user-global rules rank first; dated specs and plans are history unless the rules say they are current.
   - **Conflict rule** (a paragraph under Sources): what the rules say to do when sources disagree; else "flag to owner, keep the safest reversible choice".
   - **Checks:** commands the rules name (test, lint, docs checks). A UI area gets the command the agent runs to see the screen (a simulator or browser script) when one exists. An area with no tool at all gets a `manual: <what to look at>` row, as do install, deploy and release steps (see Rules).
   - **Ripple map:** pairs the rules name ("update X with Y"), translation pairs, and files that `git log --name-only` shows changing together often.
   - **Extra angles:** every angle the rules ask reviews to cover that the four built-in reviewers do not (for example edge cases, API and data, other open work). None named: use the template's three.
2. Save the draft to the session scratchpad. Ask the owner whether to save it into the repo, in the same message as the Step 1 questions. **Never write it into the repo without a yes.** Once saved it is shared project truth and gets committed with the work.
3. Do not wait for the answer: use the draft for this run.

## Step 1: requirement ledger (before the work)

Best run at the start of the task. If the work is already done, run it now anyway, from the task description, not from the result. A ledger that a calling skill already built is used as is.

1. From the task (ticket, request, spec) write a `Touches:` line at the top of the ledger: features, screens, APIs, files, commands, terms.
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

## Step 2: review round (after the work, or on a plan)

Dispatch the four reviewers (`source`, `coverage`, `consistency`, `ripple`) **in parallel, in one message**, as `general-purpose` subagents. Each prompt = the matching file in `reviewers/` + `reviewers/_output.md` + this context block (all paths absolute):

```
Gate: <plan | result>
Scope: <files / diff command / ref>
Ledger: <absolute path>
Review sources: <absolute path to .claude/review-sources.md, or the draft path>
Round: <n>. Changed since last round: <files/lines, or "first round">
Already rejected findings (do not repeat unless you have new evidence): <list or none>
Owner decisions and open owner items (do not raise again): <list or none>
Task rules: <rules from a skill that calls scry, or none>
Live sources: <how reviewers open each source in review-sources: a browser tab of their own for Drive or web docs, read calls for trackers>
```

**Task rules.** A skill that runs scry on its own output (for example a report skill) may set its own sources, checks, follow-up rule, reviewer model and how its per-line verdicts map onto `_output.md` (e.g. a wrong line = `high` finding, a line that cannot be checked = UNREACHABLE). Pass them in `Task rules`; for that task they win over review-sources. Output always stays in the `_output.md` format.

If review-sources has an **Extra angles** section, also dispatch one reviewer per angle, with `reviewers/angle.md` + `reviewers/_output.md` + the context block + `Angle: <the angle's line>`. Extra angles follow the same scope rules as `source`.

Give them **only** that. Never pass your reasoning, your summary of the work, or "I think X is fine": that anchors them on your reading, which is the thing being checked.

Read-only never means "no live sources": the context block must leave the reviewers free to read every source in review-sources the way it says (a browser tab of their own for Drive or web docs, read calls for trackers). Only Task rules may narrow how, never to nothing.

Reviewers are read-only. They must not edit, commit, push or post.

## Step 3: verify, fix, check

1. **Verify each finding at its source yourself.** Reviewers are wrong sometimes. Valid → fix. Invalid → add to the rejected list with the reason and the quote that disproves it.
2. Fix all valid findings.
3. Run the project's checks from review-sources for the touched areas, again after every fix that touches that area (a UI check included: a fix only covered by tests is not checked on screen). Read the output to the end. A failure is a finding. A check that can run is run; one left unrun goes in the report with the reason, and "no time" is not a reason. For a plan, nothing is built yet: the checks are read-only tries of what the plan relies on (the route, field, command, file or permission exists and behaves as the plan says).

## Step 4: loop

- Next round scope: `source`, `coverage`, `ripple` look at what changed since the last round. `consistency` always reads the **whole** result (a local fix can break a far part).
- **Clean round:** a full round (all reviewers + checks) with no new valid `high` or `medium` finding (severity per `reviewers/_output.md`; a failed check counts as `high`). Its `low` findings are still fixed or rejected, without another round.
- **Stop** at the first clean round once the round count ≥ min rounds (review-sources, else 2).
- A finding only the owner can clear (decision, access, permission) is listed as open. It does not keep the loop going.
- **Check-in at 8 rounds:** stop, report what is still open, and ask the owner whether to go on. Going past 8 is the owner's call, so this agrees with project rules that say "until clean": the open findings become owner items.
- A finding that comes back after being fixed twice: stop looping on it and ask the owner, with both attempts. It becomes an owner item.

## Step 5: report

```
Review: <n> rounds, clean at round <k> (min <m>)  | or: check-in at round 8, <x> open, owner asked
Round 1: <reviewers ran>; found <n>: <short list>; fixed <n>; rejected <n> (<why>)
Round 2: ...
Checks: <command> -> <result>   (one line each; "not run: <why>" for any skipped)
Unverified: <item> - <why>
Open for owner: <item> - <what decision is needed>
```

Never say "no issues" for something not checked. A check that did not run is reported as not run, never as passed.

## Rules

- No round commits, pushes, posts or sends anything outside the repo. Ask-before rules of the project and the user still hold.
- The work itself may edit `.claude/review-sources.md` when the task adds a source, check or ripple pair (a project rule may require it). Reviewers never edit it. A finding about it is fixed in Step 3 only when that file is part of the task; otherwise it is suggested at the end and the owner decides.
- Checks never include install, deploy, release, publish, or any command that writes outside the repo or a temp dir (live config, shared services). Such a step is a `manual` check for the owner. A UI check that only builds and runs the app on a local simulator or browser to see the screen is not one of these: it is a check the agent runs.
- Reviewers are told they are read-only; nothing else enforces it. Keep their prompts to the files in `reviewers/` plus the context block.
- Cost: several subagents per round is the point; do not merge them into one reviewer to save tokens.
