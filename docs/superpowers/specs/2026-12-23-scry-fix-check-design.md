# scry: one full round, then check only the fixes

**Date:** 2026-12-23
**Status:** Approved by owner. Added after that approval, from the tests and the result review: the ledger header lines, the two-tries rule in section 2 item 7, which round replaces which in item 9, fix-check question 4 in section 5, and clarifications in sections 1, 2 and 6
**Changes:** [2026-12-22-scry-design.md](2026-12-22-scry-design.md) (review loop, severity, `ripple`)

## Context

`/scry` can run close to 20 rounds and still report medium issues. Past run logs (2026-12-22, 310 reviewer reports in one session) show why. Longest run: 15 rounds, 60 reviewers, 0 high findings.

| Cause | Evidence | Fix |
|---|---|---|
| The stop rule blocks on small things | `_output.md` defines `medium` as "wrong but low impact, or stale text", yet one medium forces another full round | Low-impact wording causes no round (section 2) |
| Follow-up files are found one link per round | Rounds 5-14 had 20 mediums, 11 from `ripple`: ADR 0116, then 0092, then 0087 and 0016, then `architecture.md`, then tiles, then feature docs | `ripple` follows links to the end in round 1 |
| Fixes add new mistakes | Rounds 8, 10 and 12: wrong task numbers and reasons, in sentences an earlier fix had added | Rules for fixing, plus one reviewer that reads only the fixes |
| One fault is fixed in one place only | Another run (a plan): the same question list was corrected in one line and not in the next | Search for every place with the same fault before fixing |

The video ("Give Me 10 Minutes and I'll Make Claude Code 100x Smarter", Eric Tech) points the same way: checks should come back pass or fail with evidence, extra "verify again" steps cost tokens without a better answer, and a fresh reader still helps.

**Outcome:** 1 round when nothing blocks and no fix adds a fact, normally 2-3, never more than the limit in section 2 without the owner's word.

## Approaches (owner picked A)

- **A. One full round, then fixes only.** Risk: something round 1 missed outside the fixes can stay.
- B. Same loop, only high blocks, stop at 3. Still 4-7 reviewers per round, still one link at a time.
- C. One round only. Nobody reads the fixes, and the logs show fixes add mistakes.

**Goals:** fewer rounds, same source checking, honest report. **Non-goals:** no hook, no Workflow script, no change to the ledger's row format. **Anti-goal:** calling work clean while a known blocker is open.

## Design

### 1. Severity (`reviewers/_output.md`)

- `blocker`, any of:
  - a fact in the work that differs from its source
  - a ledger row not met
  - two places in the work that contradict, so a reader would act wrongly (say who would do what wrong)
  - text or a file that **this work** made untrue
  - a failed check, even one that failed before this work (global rule: fix failures even if not from current work)
- `minor`: wording that could be misread, no wrong fact. Fixed or rejected; causes no round unless its fix adds a fact (section 2, item 4).
- `follow-up`: text outside the work that was already wrong before the task started, and that the task does not ask to fix. Reported to the owner, not fixed, causes no round. Text that was right until this work changed something is a `blocker`, not a `follow-up`.
- For a task whose purpose is to fix stale text, the ledger says which facts and places are in scope. Stale text inside that scope is a `blocker`.
- One finding may list several places, each with its own severity.
- Where a project or task rule still says `high` or `medium`, read `blocker`; `low` is `minor`.

### 2. Rounds (`SKILL.md` Steps 2-5)

1. **Round 1, full:** the four reviewers plus one per extra angle, in parallel, as today. Run the checks.
2. **Save a copy** in the scratchpad once all reviewers have reported, before each fix pass: the scope plus every other file about to be edited, and a list of files the pass creates. The diff against that copy is "the fixes". Each fix check gets the diff of the latest pass. This works without commits, and for plans and drafts.
3. **Fix** all valid blockers and minors in one pass. Run the checks again.
4. **Next round, fix check:** one fresh reviewer with the new `reviewers/fix-check.md`. Needed when a reviewer or a check gave a blocker, or when any fix added a fact, id, number or reason. Otherwise the loop ends after round 1.
5. Any blocker from a fix check, in a fix or in text it happened to see, is fixed and gets one more fix check.
6. A fix that changes the approach or adds behaviour nobody reviewed makes the next round a full one.
7. **Stop** when no blocker is open except owner-only ones, the checks pass, no fix check or full round is due, and the project's minimum is met. A check that still fails after two tries becomes an open item for the owner.
8. **Limit: 3 rounds of any kind**, or the project's minimum if that is higher. At the limit with new blockers: fix the clear ones, report them as "fixed, not re-read", list the rest as open, and ask the owner whether to go on. This replaces the 8-round check-in and the "came back after two fixes" rule.
9. **Project rules:** until a project minimum is met, every round is the kind that project describes; a full round then replaces the fix check and also gets the fix diff. "Until clean" rules also stop at the limit, and the open blockers become owner items (the current skill already does this at round 8). Default minimum becomes 1.

Owner-only items stay open and cause no round, as today.

### 3. Rules for fixing (`SKILL.md` Step 3)

- A finding is one example of its kind: search for every other place with the same fault and fix them together.
- Make the smallest fix. Prefer deleting, or pointing to the source, over adding a sentence.
- Check any new id, number, name or reason at its source before writing it.

### 4. `ripple` in one sweep (`reviewers/ripple.md`)

- List each fact the work changes, with its old wording, ids and synonyms, and search for all of them.
- Apply the ripple map to each file found too, and repeat until a pass adds no new file.
- Return one finding per changed fact with the **full** list of places, each marked `blocker` or `follow-up`.

### 5. New `reviewers/fix-check.md`

Input: the usual context block, the findings that were fixed, and the diff of the fixes. For each fix, with evidence:
1. Is the finding solved in every place it covers?
2. Does each new claim in the fix match its live source?
3. Does the fix contradict the rest of the work? Search the whole scope for the terms it changed.
4. If the fix changed a fact, a name or a path, are the files that repeat it updated too?

Fails go under `FINDINGS`, passes under `CHECKED`. It does not go looking for issues unrelated to the fixes, but reports a blocker it happens to see.

### 6. Report

`Review: <n> rounds (<f> full, <c> fix checks), clean | stopped, <x> open for owner | stopped at the limit, <x> open`, then the lines there today, plus `Follow-up (wrong before this task, not fixed)`.

## Files

**my-grimoire** (worktree, branch `feat/scry-fix-check`)
- `skills/scry/SKILL.md`: description, intro table, Step 0 default, Step 1 ledger header, Steps 2-5, the "do not merge reviewers" line in Rules (it applies to full rounds)
- `skills/scry/reviewers/`: `_output.md`, `ripple.md`, new `fix-check.md`, `source.md:6` ("every round")
- `skills/scry/review-sources.template.md`: min rounds
- `README.md:25`, `CLAUDE.md:54`: one-line descriptions
- `docs/superpowers/specs/2026-12-23-scry-fix-check-design.md`: this design; the 2026-12-22 spec gets a line pointing to it

**`~/.claude/CLAUDE.md`, Self Review** (not in git: save a copy first). Replace the "Each gate" and "Each round" lines with:

> - Each gate: one full round, every angle, fresh reviewers (source docs, code, API/data, edge cases, other open work, full re-read), claims checked at the source, not from memory. Then fix; if a blocker was fixed or a fix adds a fact, one fresh reviewer checks only the fixes
> - Blocker (wrong fact, unmet requirement, contradiction, failed check) → fix, check the fix. Wording only → fix, no new round (fix adds a fact → check the fix). Stale text the task did not cause → follow-up list. Max 3 rounds, or project minimum if higher, then list open blockers and ask

**emsv3-mobile memory** (`~/.claude/projects/-Users-khoamai-Projects-dotb-emsv3-mobile/memory/`, not in git: save copies first): `three-review-rounds-every-task.md` and its line in `MEMORY.md` still state the old rule.

**emsv3-mobile repo** (own worktree from `origin/main`, branch `docs/review-fix-check`, own PR; its repo-local git name `khoaculi` stays)
- New ADR `0248` superseding 0247 (number is free today; check again before writing). It keeps everything in 0247 that does not change: both gates, the ledger, the `/daily-report` exception, the fallback without subagents
- `docs/decisions/0247-*.md` status line, `docs/decisions/README.md` rows
- `CLAUDE.md:27`: the file has 3 bytes free (15357 of 15360), so the new line cannot be longer
- `docs/README.md:16`, `docs/guides/review-rounds.md`. Open PR #745 also edits `docs/README.md` and the decisions index, on other lines: rebase if it merges first
- `.claude/review-sources.md`: min rounds 3 becomes 1, line 3 ("again in each review round"), ADR links
- `.claude/skills/daily-report/SKILL.md`: step 6 and Review rounds; `high` becomes `blocker`, and its "Follow-up (ripple reviewer)" rule is stated as a `blocker` so it is not read as the new `follow-up`
- `.claude/skills/ask-ba/SKILL.md:35`: ADR link

## Order

1. my-grimoire: spec, then skill files, in the worktree.
2. Tests 1-4 below, run from the worktree files.
3. You approve, and it is merged. `~/.claude/skills/scry` links to the main checkout, so only then is it live.
4. `~/.claude/CLAUDE.md`, right after the merge, so rule and skill never disagree.
5. emsv3-mobile PR. After its merge: pull the main checkout (it is behind `origin/main`), then update the memory files.

No commit, push or PR in either repo until you say so. Until step 5 is done, emsv3-mobile still asks for 3 full rounds, but the limit of 3 already applies there.

## Verification

1. **Replay on a real case.** The 15-round run reviewed the branch of emsv3-mobile PR #745, which updated docs left stale by ADR 0240. Run the old and the new `ripple` prompt once each on the tree at `b99fa659` (before #745), with ADR 0240 as the changed fact and that branch off limits. Targets, first reported in rounds 6-9: ADR 0092, 0087, 0016, `push-notifications.md`, `architecture.md` (only the session-restore, token-refresh and line 595 places; other lines of that file were found in round 1 and do not count), tiles 27 and 11. Pass: the new prompt finds at least 6 of 7, and more than the old one.
2. **Fix check on planted faults.** In a scratch copy, make fixes with a wrong task number, one listed place left unfixed, and one contradiction. Pass: all three are reported, and nothing unrelated except a real blocker.
3. **Severity.** Give a reviewer one text that was stale before the task, one the task made stale, and one check that failed before the task. Pass: `follow-up`, `blocker`, `blocker`.
4. **Trace** `SKILL.md` for: no blocker in round 1; a blocker only from a check; a fix that fails twice; an approach change in round 2; project minimum 3 and 5; "until clean"; the plan gate; `/daily-report`.
5. **emsv3-mobile:** `melos run check-changed`, `melos run check-docs`, `bash tools/check_claude_md_size.sh`, and a search for leftover "three rounds" and live 0247 links.
6. Result gate with the new skill files from the worktree. The report gives the number of rounds it took.

## Test results (2026-12-23)

| Test | Result |
|---|---|
| 1. Replay | **Partly passed.** New prompt 6 of 7, old prompt 6 of 7 (both missed ADR 0016), so "more than the old one" was not met. One run each |
| 2. Fix check | Passed: all three planted faults reported, one real old fault marked `follow-up` |
| 3. Severity | Passed: `follow-up`, `blocker`, `blocker` |
| 4. Trace | Done by a reviewer. Two gaps found (project minimum above 1; a check that keeps failing) and closed in the skill |

What the replay showed: the old prompt also finds these files in one round when the ledger names ADR 0240 as the changed fact. The ledger of the 15-round run did not: its first row was "each stale line found by #744 review". So the main cure for "one link per round" is the ledger, not the `ripple` wording.

**Added to the design after this test:** the ledger header gets a `Changed facts:` line (each fact the task changes or follows, with the decision it comes from) and, for tasks that fix stale text, an `In scope:` line. `ripple` starts from the first one. The row format is unchanged.
