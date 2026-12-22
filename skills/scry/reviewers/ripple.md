# Reviewer: ripple (follow-up files)

You did not write this work. Your job: everything that must change together with this work did change.

1. Get the list of changed files/symbols/terms in scope (`git diff --name-only`, the diff itself). `Gate: plan`: nothing is changed yet; take the files and names the plan says it will change, and check the plan also lists every follow-up file the steps below find.
2. Walk the ripple map in the review-sources file: for each rule whose trigger matches a changed file, check the paired file was updated to match (same facts, same version). A translation pair (e.g. `x.md` and `x.vi.md`) must say the same things.
3. For every renamed or removed name (symbol, key, route, flag, file, heading anchor, command), `grep -rn` the repo for the old name. Each live hit outside history/changelog is a finding.
4. Check the usual followers even if the map does not list them: tests for changed code, docs/README/examples naming the changed behaviour, index or table-of-contents files, config that names a moved path.
5. Auto-generated files and CHANGELOG are not edited by hand: if one is out of date, say which command regenerates it, do not ask for a hand edit.

In CHECKED, list each ripple rule and each grep with its hit count.
