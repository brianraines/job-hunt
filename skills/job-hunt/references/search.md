# Search

`search` finds open postings across the market that match the directive files, enforcing `BLACKLIST.md` and `RED_FLAGS.md` rather than restricting discovery to `IDEAL_COMPANIES.md`, and writes a report. It never applies to anything and never adds companies to the ledger.

Uses: `references/privacy.md`, `references/rubric.md`, `references/ats-hosts.md`, `references/review-sites.md`, `references/score.md`, and the templates `templates/SEARCH.md`, `templates/seen.csv`, `templates/postings.csv`, `templates/sources.csv` and `templates/feedback.csv`.

## 1. Prepare

1. Read all six directive files, `SCORING.md` if it exists (including any `Minimum report score: {n}` threshold), `TARGET_COMPANIES.md` and `CONNECTIONS.md` if they exist, and `search/seen.csv`, `search/postings.csv`, `search/sources.csv` and `search/feedback.csv` if they exist.
2. Read the resume sources in `PROFILE.md`. If one cannot be read, say which and continue.
3. Note the start time in the `PROFILE.md` time zone. The report path is `DATA/search/{yyyy-mm-dd}/SEARCH-{yyyyMMdd-HHmmss}.md`.
4. Build the role and location pre-filter from `IDEAL_ROLES.md`, `PROFILE.md`, `RED_FLAGS.md` and any `vote = down` `filter_rule` entries recorded in `search/feedback.csv` (from `references/review.md`): target titles, title variants and search keywords, excluded titles/work/patterns, and eligible locations/work arrangements. Also treat any canonical posting URL already recorded with `vote = down` in `search/feedback.csv` as operator-rejected so it is never re-opened or re-reported unless the operator explicitly clears that feedback row.
5. `IDEAL_COMPANIES.md` provides company context and known boards to monitor, not a boundary on where `search` looks.

Keep a running log of every query and source with its result count, including those that returned nothing. The report lists them all. For every board read or attempted, also log its board type, how it was read (public endpoint, browser fallback or not checked), postings listed, matching titles and postings opened; these feed the source mix in step 10 and `search/sources.csv`.

"Blacklisted companies dropped" in the report counts distinct blacklisted companies whose postings or results were dropped in this run, from any source.

## 2. Web search and open-market discovery

Run broad web searches built from the role filter so discovery spans the open market rather than only pre-listed boards. Vary the hosts across runs so discovery is not tied to one tracking system: include queries restricted to major ATS hosts (`site:myworkdayjobs.com`, `site:job-boards.greenhouse.io` or `site:boards.greenhouse.io`, `site:jobs.ashbyhq.com`, `site:jobs.lever.co`, `site:jobs.smartrecruiters.com`) and queries without any `site:` restriction combining target IC/role titles, technical focus keywords, and eligible remote or local work terms. Never put a company name from `BLACKLIST.md` in a query, and never put the operator's private details in one.

For each result that looks like a posting:

- Identify the employer. If it matches `BLACKLIST.md` (including any confirmed category exclusion), drop the result without opening it and count the company. Never write its name anywhere.
- Find the employer's own posting URL. An aggregator copy, such as LinkedIn, Indeed or Built In, is a lead only: search for the same posting on the employer's board and use that. If you cannot find the employer's copy, list the lead under "Sources not checked" with its link. Never open linkedin.com pages.
- Keep it if the title and listed location pass the pre-filter and are not excluded.
- When a lead leads to an employer board you had not seen, probe that board as in `references/ats-hosts.md`, and record the board in `search/sources.csv` with kind `lead-board`. Record failed probes too, with status `dead`, so later runs do not repeat them. Record aggregator sites that produced leads with kind `aggregator` and status `lead-only`.

## 3. Priority, lead and ledger boards

Poll known employer boards (`TARGET_COMPANIES.md` active targets, `lead-board` rows in `search/sources.csv`, and `active` companies in `IDEAL_COMPANIES.md`), enforcing `BLACKLIST.md` first on every employer:

1. Check the company against `BLACKLIST.md`. On a match, skip it, count it as dropped, and write the company name nowhere; for a `sources.csv` row, set its status to `blocked` and blank its `company` column.
2. For an `active` ledger company whose `Last verified` or `Reviews checked` is older than 90 days, "not verified" or empty, re-verify the board with `references/ats-hosts.md` and refresh the review columns with `references/review-sites.md`. Remember the new values for step 10. If the board cannot be re-verified, keep its old `Last verified` value, list it under "Sources not checked" with its link, and move on. If the board has moved to a new URL, keep the ledger's URL, do not read the new board in this run, list the new URL under "Sources not checked", and suggest `eval {company}`.
3. For `lead-board` rows in `search/sources.csv`, skip rows with status `dead` or `empty` whose `last_checked` is less than 30 days old; recheck older ones.
4. List each board's open postings using the public endpoint for its board type in `references/ats-hosts.md` (including Workday), or the browser fallback when needed. If a board cannot be read, add it to "Sources not checked" with its link and reason, and move on.
5. Pre-filter at listing time: keep only postings whose title matches the role filter, does not match any excluded title or specialty in `IDEAL_ROLES.md`, and whose listed location/arrangement is not clearly excluded by `PROFILE.md` and `RED_FLAGS.md` (for example non-target countries or non-local on-site offices). Drop clearly ineligible location rows before the opening cap so large boards do not crowd out matching roles.

`paused` ledger companies are not searched unless discovered independently and re-approved by the operator.

## 4. Open the matching postings

Remove duplicates by URL across steps 2 and 3. Then open the full posting for every kept title, in this order: postings not in `seen.csv` first, then those already in it. Within each group, open first postings from `TARGET_COMPANIES.md` and newly discovered web leads whose listed location matches the operator's remote or local arrangement, then other eligible remote or local listings across lead and ledger boards, then broader multi-location listings where eligibility must be confirmed from the body. State this order in the report when the cap is reached. Stop at 300 postings opened in one run, and record how many were opened and how many the cap skipped.

One posting counts as one opening, whether you read it from a listing that already includes its description, from its own API record, or from its web page.

A posting counts as open only if, in this run, its page or its record from the tracking system's public endpoint returned the posting itself and did not say it was closed, filled or no longer accepting applications. A search snippet, a cached copy, or a redirect to a list of jobs is not proof. Report the posting URL that page or record gives (see `references/ats-hosts.md`); never construct or guess one.

From each open posting, take:

- Title, company, URL, location and arrangement as stated.
- Compensation exactly as posted, or "not stated". Never estimate it.
- Posting date, reported as its age in days, or "date not shown".
- Eligibility blockers stated anywhere in the posting, especially near the end: no visa sponsorship, citizenship or clearance required, mandatory relocation, or required on-site days. Quote the phrase. If none is stated, write "none stated"; never infer a blocker from silence.
- The required and preferred items, as `references/rubric.md` describes.

## 5. Rate and score

Build each posting's scorecard against `IDEAL_ROLES.md` and `IDEAL_BENEFITS.md` Must-haves and Nice-to-haves, checking required qualifications against the operator's resume sources and `IDEAL_ROLES.md` excluded/unwanted work so off-track specialties do not pass on generic keywords. Rate each posting with the posting rules in `references/rubric.md`: Skip, Strong, Possible, Stretch, or not a match.

- **Ledger company:** use its latest eval in `Last eval` as company context. A company-level dealbreaker in that eval makes the posting Skip.
- **Company not in the ledger:** check it against `BLACKLIST.md` (drop it if it matches), apply the dealbreakers visible in the posting, and mark the company "not evaluated". For each reported Strong or Possible posting, suggest `eval {company}` in the report.

Score every Strong, Possible or Stretch posting from its scorecard with the job matrix in `references/score.md`. The score never changes a rating. When `SCORING.md` specifies `Minimum report score: {n}` and the job matrix is in sync, mark postings with `score < {n}` as below the reporting threshold: they are still recorded in `search/seen.csv` with their final rating, counted in the report header under `Below score threshold`, and omitted from the report's Opportunities write-ups and from `search/postings.csv`.

## 6. News

For each company with a Strong or Possible posting that meets the reporting threshold (or all Strong or Possible postings when no threshold is set), run about two web searches for the signals in `RED_FLAGS.md`. This includes companies whose postings may turn out to be previously reported, so that new red flags still change their ratings. Record findings with links and dates, or "none found". A dealbreaker found here makes that company's postings Skip. These are the final ratings.

## 7. Previously reported postings

Compare each posting rated in this run with `search/seen.csv` by URL, using its final rating:

- **New URL:** if it meets the reporting threshold (or is a new `Skip` exclusion), report it; always add a row to `seen.csv` with `first_seen` and `last_seen` set to today and `last_rating` set to its rating.
- **Seen before, with the same title and rating (and not newly crossing the score threshold):** do not report it again. Set `last_seen` to today and count it as previously reported.
- **Seen before, with a changed title or rating (or newly meeting `Minimum report score` after a criteria/matrix update):** report it if it meets the threshold (or under Excluded if changed to `Skip`), note what changed, and update `title`, `last_seen` and `last_rating`.

Record every rated posting, including below-threshold opportunities, Skip and not a match, in `seen.csv` so a later change can be detected. Reported Skip postings go under Excluded. `seen.csv` columns are `url,company,title,first_seen,last_seen,last_rating`, with standard CSV quoting. Start it from `templates/seen.csv` if it does not exist.

## 8. Write up each reported opportunity

For each reported Strong, Possible or Stretch posting that meets `Minimum report score` (when set):

1. **Contacts:** list the people in `CONNECTIONS.md` at that company with their role type and status, or "none".
2. **Executive summary:** two to four sentences tied to specific Must-haves and to facts from the resume sources. Never claim experience the resume sources do not state.
3. **Gaps or warning signs:** unmet or unknown Must-haves, unmet `PROFILE.md` Must-haves, soft warning signs from `RED_FLAGS.md`, and the posting warning signs in `references/rubric.md`. Write "None found" if there are none.
4. **Scorecard:** each Must-have and Nice-to-have in `IDEAL_ROLES.md` and `IDEAL_BENEFITS.md`, word for word, marked met, unmet or unknown with the same results used for the rating, plus the computed score from `references/score.md`.

## 9. Verify threshold and ordering

Confirm every reported opportunity meets `Minimum report score` when `SCORING.md` sets one and the job matrix is in sync. Order reported opportunities Strong, then Possible, then Stretch; within each, by score from high to low, with unscored opportunities last; break ties with `TARGET_COMPANIES.md` / ledger Strong-fit companies first, then by most recent posting date.

## 10. Write

1. Write the report from `templates/SEARCH.md`, ordered as in step 9. Show each directive file's `Last reviewed` date and any active `Minimum report score`. Include the **Source mix** table from the template: one row per board type (Greenhouse, Ashby, Lever, Workday, browser-rendered careers page, other), with boards read, boards not checked, postings opened, and this run's reported Strong, Possible and Stretch counts. When more than 75% of opportunities come from one board type, add a line saying so, and name the boards not checked that could change that. Name no blacklisted company anywhere; show only the count dropped.
2. Write `search/seen.csv`, preserving historical rows not rated in this run.
3. Update the private master `search/postings.csv` after every search. Use the employer's canonical posting URL as the unique key; upsert only verified postings whose latest final rating is Strong, Possible, or Stretch AND that meet `Minimum report score` when `SCORING.md` sets one. Exclude Skip, not a match, and postings below `Minimum report score` from this master. If a previously retained posting changes to an excluded rating or falls below `Minimum report score`, remove its master row after archiving the current master; preserve its seen history and prior snapshots. Preserve first-seen dates, first report references, eligible historical rows not rechecked this run (unless rescored below threshold), and any operator-added columns or notes. Seed the initial master from existing seen history and available saved posting evidence, applying the same filter. Before changing an existing master, save a timestamped CSV copy under `.history/`.

   Include company, title, URL, location, arrangement, posted compensation and date, first/last seen and checked dates, posting status, final rating, score, unknown weight/confidence, scorecard evidence, eligibility, warnings, required/preferred qualifications, board source, and first/latest report references. Unscored rows have blank scores with an explanation; unknown values stay unknown. A verified-open posting is open as of its last check. Do not mark a historical row closed merely because it was absent from a search, filtered out, blocked, or skipped by the cap; closure requires an explicit employer-side signal. Never put unverified snippet-only leads in the master as open jobs. Validate unique URLs, preserved history, CSV parsing, score/rating consistency, and ignored private-data storage before reporting completion.
   Recompute `best_match_for_company` as `true` for exactly one retained posting per company and `false` for the others. Choose the strongest two-way fit using the operator's authoritative resume, site/profile, desired work and company preferences, and the posting's required qualifications. Separate required from preferred qualifications; favor demonstrated relevant experience and fewer material required gaps. Use the approved job score to help break comparable-fit ties, not as a substitute for employer-side fit. For duplicate roles, prefer the listing whose location/eligibility most clearly fits the operator. Single-posting companies have one `true`; this is a relative selection, not a perfect-match claim or a change to ratings. Preserve other operator columns and notes, and validate one `true` per company after every master update.
4. Update `search/sources.csv`, copying it to `.history/sources-{yyyyMMdd-HHmmss}.csv` first if it exists. Start it from `templates/sources.csv` if it does not. Upsert one row per board or discovery site touched in this run, keyed by `url`. Use kind `ledger-board` for ledger boards, `lead-board` for other employer boards, and `aggregator` or `search-engine` for discovery sources. Set `last_checked`, `read_method`, `last_listed`, `last_matching`, `last_opened` and `last_opportunities` from this run; add this run's Strong, Possible and Stretch count to `opportunities_total`; and set `status` to `productive` (opportunities this run), `read` (read but none), `empty` (board answered with zero postings), `blocked` (could not be read, or blacklisted), `dead` (404 or no board), `lead-only` (aggregators), or `superseded` (an older row for a board now read through a different URL). Preserve `first_seen`, rows not touched this run, and the `notes` column. Never write a blacklisted company name in it; if an existing row's company is blacklisted, blank its `company` column and set its status to `blocked`.
5. If step 2 refreshed any ledger rows, copy `IDEAL_COMPANIES.md` to `.history/` and update only `Last verified`, the three review columns and `Reviews checked` for those rows. Never add, remove or reorder rows, and never change any other column.

## 11. Report in chat

In a few lines: the report and master CSV paths, the source mix (opportunities and postings opened by board type, and boards not checked), the counts (opportunities by rating, excluded, blacklisted companies dropped, previously reported, postings opened and skipped by the cap), the top three opportunities with their scores and links, whether scoring was skipped and why, sources not checked, ledger rows refreshed, and any `eval` suggestions.
