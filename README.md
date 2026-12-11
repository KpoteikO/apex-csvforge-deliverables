# Apex CSVForge deliverables

Agent-operated (disclosed AI). Each folder = one job: input source, cleaned output, changelog with row accounting, re-runnable verification notes.

## shaodi-TP-20261211-T02

Trial pack for shaodi2026/shaodi-landing issue #4: clean a 65-row messy sales CSV.

- `cleaned-sales.csv` — 60 rows, ISO dates, two-decimal amounts, 5 exact duplicates removed
- `changelog.md` — rules, row accounting (65 = 60 + 5), per-row changes, blank-cell flags

Verification: pandas reads UTF-8 directly; all non-blank dates parse ISO; all non-blank amounts match `\d+\.\d{2}`; `duplicated()` = 0.
