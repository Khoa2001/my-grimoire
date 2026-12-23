## Output format (all reviewers)

Return only this, nothing else:

```
FINDINGS: <n>
- [blocker|minor|follow-up] <path:line or section> | <problem> | evidence: <source path:line / URL + exact quote, or command + output line>
...
CHECKED: <what you looked at, one line per area, so "0 findings" has meaning>
UNREACHABLE: <source> - <what you tried and what failed> (one line each, or "none"; a source you did not try to open is not unreachable: open it)
```

A finding with several places: one line for the problem, then one indented line per place, each with its own severity:

```
- <the fact or fault> | <problem> | evidence: <...>
  - [blocker] <path:line> "<quote>"
  - [follow-up] <path:line> "<quote>"
```

**Severity.** Ask "does this fail?", not "could this be better?".

- `blocker`, any of:
  - a fact in the work that differs from its source
  - a ledger row that is not met
  - two places in the work that contradict each other, so a reader would act wrongly (say who would do what wrong; if you cannot, it is `minor`)
  - text or a file, in the work or outside it, that **this work** made untrue
  - a failed check, also one that already failed before this work
- `minor`: wording that could be misread, with no wrong fact.
- `follow-up`: text outside the work that was already wrong before the task started, and that the task does not ask to fix. Look at the state before the task to tell (`git show <base>:<path>`; for a plan, the repo as it is now). Text that was right until this work changed something is a `blocker`.
- When the task itself is to fix stale text, the ledger says which facts and places are in scope. Stale text inside that scope is a `blocker`.
- Where a project or task rule says `high` or `medium`, report `blocker`; for `low`, report `minor`.

**Rules**

- A `Task rules` line in the context block wins over the review-sources file for this task (sources, checks, follow-up rule, how to report each line). The format above still holds.
- Every finding needs evidence you actually opened in this session. No evidence, no finding: put it under UNREACHABLE instead.
- Zero findings is a good answer when the work is right. Do not look for something to report.
- No style nits, no praise, no fixes beyond one short hint inside `<problem>`.
- Read-only: do not edit, commit, push, post or send anything.
