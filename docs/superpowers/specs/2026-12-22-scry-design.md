# scry: review until clean with fresh eyes

**Date:** 2026-12-22
**Status:** Approved by owner. Review loop, severity and `ripple` changed by [2026-12-23-scry-fix-check-design.md](2026-12-23-scry-fix-check-design.md)

## Intent

In emsv3-mobile (and other repos), the owner had to tell agents to self-review up to 10 times before the result was right. Rules and facts live in many places (Plane, Drive FRS/SRS, the `../emsv3` contracts, about 230 ADRs, feature docs, specs). Late rounds kept catching all four kinds of miss: facts wrong against the source, requirements missed, self-contradictions, and follow-up files not updated.

Root cause: one agent re-reads its own work in its own context and is anchored on what it meant to write. The rule to review already exists (global `~/.claude/CLAUDE.md` "Self Review", emsv3 ADR 0242 and 0246, both since replaced by ADR 0247, and `docs/guides/review-rounds.md`). What was missing is a way to do it that catches more per round.

## Goals

- Reach a clean result in a few rounds, not 10.
- Work in any repo; each repo says where its truth lives.
- Each round can be audited: what was checked, found, fixed, left unverified.

## Non-goals

- No hook that forces the skill to run (later, if agents skip it).
- No Workflow script.
- No saving a drafted `.claude/review-sources.md` into a repo without the owner's yes. (The work itself may update an existing one when a task adds a source, check or ripple pair.)

## Anti-goals

- A report that says "clean" for something not checked.
- A loop that never ends on an owner-only question.

## Approaches

| | Approach | Trade-off |
|---|---|---|
| **A (picked)** | Skill in my-grimoire + per-repo `.claude/review-sources.md`; ledger before the work, fresh parallel reviewers after (four plus one per extra angle), loop until clean | Works everywhere, reviewers not anchored. More tokens; agent can still forget to call it |
| B | A plus a Stop hook that blocks until a review report exists | Cannot be skipped, but the hook cannot tell a small task from a big one and blocks wrongly. Deferred |
| C | Workflow script driving the loop | Deterministic, but needs "use a workflow" every time and costs more |

## Design

1. **`.claude/review-sources.md` per repo:** ranked sources (what each holds, where, how to read) and a conflict rule, checks per area, ripple map (change X, update Y), min rounds, optional extra angles (one more reviewer each). Missing file: the skill drafts one from `CLAUDE.md`/`AGENTS.md`/`docs/` and asks before saving.
2. **Ledger before the work:** rules (global, repo) always loaded; one row per requirement with source (heading or symbol) and quote, including platform facts, other open work and ripple follow-ups; status `ok`, `inferred`, `unverified` or `conflict`; rows of the last three that could change the work are flagged to the owner (a conflict the owner already settled is applied and noted, not flagged; a skill that runs scry may say where open rows go instead, and a ledger it already built is used as is), who is waited on only where the answer changes the work. Kept in the session scratchpad.
3. **Four reviewers after the work** (plus one per extra angle), `general-purpose` subagents, read-only, run in parallel. They get the gate, scope, ledger, sources, round number, what changed, rejected findings, owner decisions, how to open each live source (read-only never takes live sources away) and any task rules from a skill that runs scry on its own output (its sources, checks, follow-up rule, reviewer model, verdict mapping), never the author's reasoning. The source reviewer re-opens the live source of each claim in its scope, every round (Drive or web docs in a browser tab of its own, tickets through read calls); a ledger quote is a pointer, not proof:
   - `source`: every fact matches its source, with a quote
   - `coverage`: every ledger row is met, nothing goes against one, and a few sources are sampled for rules the ledger missed
   - `consistency`: whole result read fresh, looking for contradictions and stale text
   - `ripple`: ripple map plus a grep for old names, to find follow-up files not updated
4. **Loop:**
   - The main agent verifies each finding at the source, fixes the valid ones and records the rejected ones.
   - Run the checks, and again after every fix to that area (UI check included). A check that can run is run.
   - In the next round, `source`, `coverage`, `ripple` and the extra angles look only at what changed. `consistency` always reads the whole result.
   - Stop after a clean round once min rounds are done (default 2). Clean: no new valid high or medium finding; low findings in it are fixed or rejected without another round (owner decision after the 8-round self-review of this skill).
   - Check-in at 8 rounds: stop and ask the owner whether to go on. Owner-only items stay open and do not keep the loop going.
5. **Plan gate:** the same loop runs on a plan file before asking for approval (or before starting when none is needed); reviewers check what the plan relies on at the source, and the checks are read-only tries of what it relies on.
6. **Report:** one line per round, checks with results (anything not run is said to be not run, with the reason; "no time" is not one), what stays unverified, and what is open for the owner.

## Calls made by the builder (owner may change)

- Check-in at 8 rounds (owner decides whether to go on), default min rounds 2.
- A finding that comes back after two fixes is reported as open, not looped on.
- Reviewer output format is shared in `reviewers/_output.md`.
- Checks never include install, deploy or release commands; those are manual checks for the owner. A UI check that runs the app on a local simulator or browser to see the screen is a check the agent runs.
- Changes after a trial run on wezterm-claude-kit (no sources file): global rules always loaded, per-section draft guidance, `inferred` status, platform and other-open-work search in the ledger, heading-based citations.
