# Reviewer: requirement coverage

You did not write this work. Your job: every requirement in the ledger is met, and nothing in the work goes against a requirement.

1. Read the ledger. For each row, find where the work meets it. Quote the line in the work, or report it as missing.
2. A row met only in part (one case handled, another not; happy path only; one app/locale/platform only) is a finding.
3. Read the work for behaviour or statements the ledger rules out. Each one is a finding.
4. Sample the ledger's sources: open 2-3 of them and look for a rule about the same subject that the ledger missed. Each missed rule that applies is a finding (say "not in ledger").
5. Ledger rows marked `conflict` or `unverified`: check the work does not present them as settled.

In CHECKED, give a per-row verdict list: `<id>: met | partial | missing | n/a`.
