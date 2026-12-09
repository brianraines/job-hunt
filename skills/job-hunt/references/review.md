# Review

`review [report]` (also invoked as `triage [report]`) steps through the opportunities in a search report one posting at a time so the operator can give each a thumbs up or thumbs down with a reason. Thumbs-up postings are saved to `DATA/search/shortlist.csv`; thumbs-down reasons are recorded in `DATA/search/feedback.csv` and turned into durable filtering rules so future `search` runs automatically filter out similar roles.

Uses: `references/privacy.md`, `references/files.md`, `references/score.md`, and the templates `templates/shortlist.csv` and `templates/feedback.csv`.

Preflight steps 1 and 2 in `SKILL.md` apply. This command reads and writes local files only and requires no web access.

## 1. Load the report and prior decisions

1. Resolve the target search report:
   - If the operator named a report path or date/timestamp, open that `SEARCH-*.md` file under `DATA/search/`.
   - Otherwise, pick the latest `DATA/search/{yyyy-mm-dd}/SEARCH-*.md` report. If no search report exists yet, say so, suggest `search`, and stop.
2. Read the six directive files, `SCORING.md` if it exists, and `DATA/search/shortlist.csv`, `DATA/search/feedback.csv`, and `DATA/search/postings.csv` if they exist.
3. Parse the ordered opportunities (`## 1. ...`, `## 2. ...`) from the report.
4. By default, skip opportunities whose canonical posting `url` is already recorded in `DATA/search/feedback.csv` (say how many were already reviewed and how many remain). If every opportunity in the report has already been reviewed, say so and ask whether the operator wants to re-review them or pick another report.

## 2. Present one posting at a time

Step through the remaining opportunities in report order, **one posting per turn** (never dump all postings into a single question). For posting `k` of `N`, show a concise summary card:

- **Progress & heading:** `[{k}/{N}] {Title} — {Company}`
- **Posting:** `{URL}`
- **Score & fit:** `{Score}` · `Fit: {Fit}` · `Company: {Company eval status}`
- **Location & compensation:** `{Location and arrangement}` · `{Compensation}`
- **Posted & news:** `{Posted}` · `{News}`
- **Why it matched:** the report's executive summary (2–3 lines).
- **Gaps / watchpoints:** the report's gaps or warning signs.

Ask the operator for their decision (using a structured question tool if available, or plain chat):

- **Thumbs up (`up` / `👍`)** — optionally with why it is a good match or notes to save
- **Thumbs down (`down` / `👎`)** — with a brief reason why it does not fit
- **Skip for now (`skip`)** — leave undecided so a future `review` run presents it again
- **Stop review (`stop`)** — end the session cleanly after saving everything decided so far

If the operator gives a thumbs down without a reason, ask one short follow-up for the reason so the filter can learn accurately (unless they prefer to reject that single posting without adding a broader filter rule).

## 3. Apply a thumbs up

When the operator gives a thumbs up:

1. If `DATA/search/shortlist.csv` exists, copy it to `DATA/.history/shortlist-{yyyyMMdd-HHmmss}.csv` once at the start of the session before modifying it; otherwise start it from `templates/shortlist.csv`.
2. Upsert one row keyed by `url`:
   - Columns: `url,company,title,location,compensation,fit,score,reason,reviewed_at,search_report,status,notes`
   - Set `reason` to the operator's thumbs-up reason (or `"Approved in review"` if none was given), `reviewed_at` to today (`YYYY-MM-DD`), and `search_report` to the report path relative to `DATA/search/`.
   - For a new row, set `status` to `shortlisted`. The `status` and `notes` columns belong to the operator: preserve an existing `status` (such as `applied` or `interviewing`) and append rather than overwrite existing `notes`.
3. Record the decision in `DATA/search/feedback.csv` (copying an existing file to `DATA/.history/feedback-{yyyyMMdd-HHmmss}.csv` once per session, or starting from `templates/feedback.csv`) with `vote` set to `up`, `filter_target` set to `shortlist.csv`, and `filter_rule` blank.
4. Save immediately so progress is never lost if the session stops midway, confirm in one line, and present the next posting.

## 4. Apply a thumbs down and refine search filtering

When the operator gives a thumbs down with a reason:

1. **Remove from master postings:** if `url` is present in `DATA/search/postings.csv`, back up `postings.csv` to `DATA/.history/postings-{yyyyMMdd-HHmmss}.csv` (once per session) and remove that row (recomputing `best_match_for_company` if another row for the same company remains). Never delete rows from `search/seen.csv` or overwrite the `SEARCH-*.md` report.
2. **Translate the reason into a search filter:** map the operator's reason to the narrowest accurate rule so `search` avoids similar false positives without over-blocking valid roles:
   - **Title, seniority, specialty, or unwanted technology** (for example *"no Go backend roles"*, *"too focused on release/DevOps"*, *"exclude data engineering titles"*): propose or add a concise entry under `Titles and work to exclude` or `Technologies -> Unwanted` in `IDEAL_ROLES.md`.
   - **Work arrangement, location, timezone, on-call, or travel** (for example *"no EST-only roles"*, *"no quarterly travel"*): add a checkable dealbreaker or signal in `RED_FLAGS.md` (and `PROFILE.md` if arrangement rules changed).
   - **Compensation** (for example *"need higher base ceiling when equity isn't offered"*): update `RED_FLAGS.md` or `IDEAL_BENEFITS.md`.
   - **Company domain or business model** (for example *"avoid corporate travel platforms"*): update `Domains -> To avoid` or `Industries and business models -> Excluded` in `IDEAL_COMPANIES.md`.
   - **Specific employer rejection** (for example *"not interested in this company"*): ask whether to mark the company `paused` in `IDEAL_COMPANIES.md`, add it to `BLACKLIST.md` (adding to `BLACKLIST.md` requires explicit confirmation per `references/files.md`), or reject only this posting.
   - **Nuanced posting pattern** (or in addition to a directive update): write a concrete, checkable `filter_rule` string in `DATA/search/feedback.csv` (for example `exclude_requirement: primary backend language is Go` or `exclude_timezone: Eastern time zone required`). `references/search.md` loads all `vote = down` `filter_rule` entries from `search/feedback.csv` on every search run.
3. **Preserve directive safeguards and scoring sync:**
   - Before modifying any directive file, copy it to `DATA/.history/{name}-{yyyyMMdd-HHmmss}.md` (once per file per session) and update its `Last reviewed` date to today.
   - Prefer updating exclusion, technology, or dealbreaker lists rather than changing the wording of `Must-haves` and `Nice-to-haves`, so `SCORING.md` stays in sync. If a thumbs-down reason requires adding or rewording a `Must-have` or `Nice-to-have`, tell the operator before changing it and remind them to confirm weights with `score jobs` (or `score companies`) at the end of the review.
   - If the broadness of a filter rule is ambiguous (for example whether rejecting one role means excluding the technology everywhere or only when required as the primary stack), confirm the exact rule wording in one line as you present the next posting.
4. Record the row in `DATA/search/feedback.csv` (`url,company,title,vote,reason,filter_target,filter_rule,reviewed_at,search_report` with `vote = down`), save immediately, state the filter rule applied in one sentence, and present the next posting.

## 5. Finish

When the last posting is reviewed or the operator chooses `stop`:

1. Report concisely in chat:
   - How many postings were reviewed in this session (`thumbs up`, `thumbs down`, `skipped`, and `remaining unreviewed` in the report).
   - Path to `DATA/search/shortlist.csv` and total shortlisted postings.
   - Bullet summary of every new filter rule added to `DATA/search/feedback.csv` and any directive files updated.
   - If any `Must-have` or `Nice-to-have` list changed, suggest `score jobs` or `score companies` to re-sync `SCORING.md`.
