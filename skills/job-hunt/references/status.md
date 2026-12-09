# Status

Shown by `job-hunt` with no subcommand, after preflight. Read files only; never write anything here.

Report, briefly:

1. Each directive file from `references/files.md`: complete or incomplete, and its `Last reviewed` date. For any file reviewed more than 90 days ago, suggest `interview`. Do not force it.
2. The number of `active` and `paused` companies in the `IDEAL_COMPANIES.md` ledger. If fewer than 20 are `active`, say so and suggest adding companies.
3. The number of ledger rows whose `Last verified` or `Reviews checked` date is more than 90 days old or missing. The next `search` refreshes them.
4. The number of companies in `BLACKLIST.md`, without naming them.
5. The number of eval reports in `evals/`, and the date of the latest.
6. The latest report in `company-hunt/`, if the directory exists, and its recommended company count; plus the number of rows in `POTENTIAL_COMPANIES.md` by `Status` and active rows in `TARGET_COMPANIES.md`, if those files exist.
7. The latest report in `search/`: its date, opportunity count and excluded count; plus the number of shortlisted postings in `search/shortlist.csv` (by `status`) and learned filter rules in `search/feedback.csv`, if those files exist. If there is no search report, say so.
8. The number of rows in `CONNECTIONS.md` by `Status` and `JOB_CANDIDATE_SITES.md` profile statuses (`live`, `not started`, `needs review`), if those files exist.
9. Scoring: for each matrix in `SCORING.md`, whether it is set and in sync with the directive files (see `references/score.md`), and the date of the latest `scores/` report of each kind. If the file is missing or a matrix is not set or out of date, say so.

End with one suggested next step, for example `interview` for an incomplete or stale file, `company-hunt` or `eval {company}` to grow a short ledger, `search` when no search has run in the last 7 days, `connect {company}` for a company with a Strong posting and no contacts, or `score companies` or `score jobs` when a matrix is missing or out of date.
