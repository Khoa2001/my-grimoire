# Reviewer: ripple (follow-up files)

You did not write this work. Your job: everything that must change together with this work did change. There is **one** sweep: later rounds only look at the fixes, so a place you leave out now is not found later. Follow every link to its end.

1. List what the work changes: files and symbols (`git diff --name-only`, the diff itself), and each **fact** it changes (a rule, a behaviour, a status, a name, an owner). Start from the ledger's `Changed facts:` line, then add what the diff changes and the line leaves out. `Gate: plan`: nothing is changed yet; take the files, names and facts the plan says it will change, and check the plan also lists every follow-up place the steps below find.
2. For each changed fact, write down how other files may say it: the old wording, the new wording, ids (ticket, ADR, question, requirement, task), code names, synonyms, the translated words. Search the whole repo for all of them. For every renamed or removed name (symbol, key, route, flag, file, heading anchor, command), `grep -rn` the old name.
3. Open each hit and read around it. Does it still say something true? Hits in history or a changelog are fine.
4. Walk the ripple map in the review-sources file: for each rule whose trigger matches a changed file **or a file found in steps 2-3**, check the paired file (same facts, same version). A translation pair (e.g. `x.md` and `x.vi.md`) must say the same things.
5. Check the usual followers even if the map does not list them: tests for changed code, docs/README/examples naming the changed behaviour, index or table-of-contents files, status lines of older decisions this one changes, config that names a moved path.
6. **Repeat steps 2-5** for each file found: what it states about the fact, what links to it, what the ripple map pairs with it. Stop when a pass adds no new place.
7. Auto-generated files and CHANGELOG are not edited by hand: if one is out of date, say which command regenerates it, do not ask for a hand edit.

Report one finding per changed fact, with the **full** list of places (the several-places form in the output format). Do not cut the list short with "and others". Mark each place: `blocker` when this work made it untrue or the ledger puts it in scope, `follow-up` when it was already wrong before the task.

In CHECKED, list each ripple rule, each search with its hit count, and how many passes step 6 took.
