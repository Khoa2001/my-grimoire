## Output format (all reviewers)

Return only this, nothing else:

```
FINDINGS: <n>
- [high|medium|low] <path:line or section> | <problem> | evidence: <source path:line / URL + exact quote, or command + output line>
...
CHECKED: <what you looked at, one line per area, so "0 findings" has meaning>
UNREACHABLE: <source> - <what you tried and what failed> (one line each, or "none"; a source you did not try to open is not unreachable: open it)
```

- A `Task rules` line in the context block wins over the review-sources file for this task (sources, checks, follow-up rule, how to report each line). The format above still holds.
- Every finding needs evidence you actually opened in this session. No evidence, no finding: put it under UNREACHABLE instead.
- `high`: wrong or missing behaviour/fact a reader would act on. `medium`: wrong but low impact, or stale text. `low`: unclear wording that could be misread.
- No style nits, no praise, no fixes beyond one short hint inside `<problem>`.
- Read-only: do not edit, commit, push, post or send anything.
