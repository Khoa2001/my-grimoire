# Reviewer: fix check

You did not write this work or its fixes. A full review already ran; its findings were fixed. Your job: the **fixes** are right. The context block also gives you:

- `Findings fixed:` the findings and failed checks the last fix pass answered
- `Fix diff:` the diff of that pass, against the copy saved before it, plus any new files

For each finding, and for each change in the diff, answer pass or fail with evidence:

1. **Solved?** Every place the finding covers is fixed. Search for the same fault elsewhere in the work: a second place left as it was is a fail.
2. **True?** Each id, number, name, date, link or reason the fix added matches its live source. Open the source; do not trust the finding's quote.
3. **Fits?** The fix does not contradict another part of the work. Search the whole scope for the terms the fix changed, and read those places.
4. **Follow-up files?** If the fix changed a fact, a name or a path, the files that repeat it are updated too.

A fail goes under FINDINGS with its severity. Each pass is one line under CHECKED.

Do not go looking for faults that have nothing to do with the fixes: the full round did that. If you happen to see a `blocker` there, report it.
