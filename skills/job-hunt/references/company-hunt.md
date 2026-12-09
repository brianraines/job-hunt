# Company Hunt

`company-hunt [focus]` uses all of the operator's directive files, resume and context sources, and scoring priorities to discover **new** companies that predictably fit as an ideal place to work—**based on company-level data points, not on whether they happen to have a matching job opening today**. It vets candidates against company and red-flag criteria, writes a persistent timestamped report, updates `POTENTIAL_COMPANIES.md` as a curated list of companies to look into and why, and asks the operator which ones to add to `IDEAL_COMPANIES.md` so future `search` runs monitor them.

It never adds companies to `IDEAL_COMPANIES.md` without explicit operator approval, and never sends private operator data or blacklisted company names in any query.

Uses: `references/privacy.md`, `references/eval.md`, `references/rubric.md`, `references/ats-hosts.md`, `references/review-sites.md`, `references/score.md`, `references/files.md`, `templates/COMPANY_HUNT.md`, and `templates/POTENTIAL_COMPANIES.md`.

## 1. Prepare and synthesize the full profile

1. Read all six directive files: `PROFILE.md`, `IDEAL_COMPANIES.md`, `IDEAL_ROLES.md`, `IDEAL_BENEFITS.md`, `RED_FLAGS.md`, and `BLACKLIST.md`.
2. Read `SCORING.md` if it exists, noting the highest-weighted company criteria when the company matrix is set and in sync.
3. Read all resume sources and `Other context sources` listed in `PROFILE.md`. If a source cannot be read in this agent, say which and continue with the rest. Never edit those sources.
4. Read `search/sources.csv`, `POTENTIAL_COMPANIES.md`, and any recent `evals/` or `company-hunt/` reports if they exist, so already-known companies are not duplicated unnecessarily.
5. Note the start time in the `PROFILE.md` time zone. The report path is `DATA/company-hunt/COMPANY-HUNT-{yyyyMMdd-HHmmss}.md` (creating `DATA/company-hunt/` if needed).
6. Parse any optional `[focus]` argument from the operator (for example a domain, location, stage, stack, or target candidate count). If none was given, aim to deeply evaluate about 10–15 promising new candidates in one run.
7. Build a **Discovery brief** synthesizing the predictable company-level signals:
   - **Resume & technical alignment:** demonstrated domains, architecture/system scale (e.g., AWS serverless, event-driven distributed systems, agentic SDLC, MCP servers), leadership/IC scope, and strongest welcome technologies from `PROFILE.md` and resume/context sources.
   - **Company parameters:** domains of interest and to avoid, stage and size, engineering culture, work arrangement and acceptable locations (remote-first hiring in TX or DFW office), preferred and excluded industries/business models, and Must-haves / Nice-to-haves from `IDEAL_COMPANIES.md`.
   - **Compensation & role tier baseline:** target seniority (Staff / Principal / Distinguished / EM) and minimum base compensation (`IDEAL_BENEFITS.md`) to assess whether a company predictably pays at that tier.
   - **Dealbreakers & thresholds:** hard dealbreakers, warning signs, and review-score thresholds (`RED_FLAGS.md`).

Keep a running log of every discovery query, source, and candidate dropped (excluding blacklisted companies, which are counted only).

## 2. Generate candidate companies from company-level signals

Source new candidates using **company-level data points** rather than current open job requisitions. Never include any blacklisted company name or private operator details (name, current employer, contact info, salary figures) in any search query or URL.

1. **Engineering culture & AI adoption signals:** search engineering blogs, CTO/VP Engineering talks, press releases, and developer-ecosystem announcements for companies publicly adopting AI-native workflows or coding agents (e.g., Claude Code, Cursor, Codex, Copilot) and strong CI/CD/testing practices.
2. **Domain, stage & business-model fit:** search for late-stage/pre-IPO, public, or established companies in `IDEAL_COMPANIES.md` domains of interest (e.g., AI, developer tools, B2B SaaS, consumer tech) matching the operator's architecture/stack strengths (cloud/AWS, distributed systems, agentic tooling).
3. **Remote-TX & DFW geography signals:** search remote-first company directories/handbooks (verifying Texas eligibility, not just "US remote" in limited states) and major technology employers with engineering offices in the Dallas–Fort Worth area.
4. **Best Places to Work ledgers:** seek out public "Best Places to Work" and top-employer ledgers online—including Built In Best Places to Work (remote, US, and Dallas), Glassdoor Best Places to Work, Great Place to Work / Fortune lists, Comparably Best Places to Work (especially engineering, culture, work-life balance, and leadership awards), and Dallas–Fort Worth regional Best Places to Work lists—extracting software/tech/cloud employers matching `IDEAL_COMPANIES.md`.
5. **Employee review sites:** scan public company profiles, engineering culture scores, and top-rated employer pages across employee review sites (such as Glassdoor, Comparably, Indeed, Built In, Levels.fyi, and Blind) to surface consistently well-reviewed technology employers, corroborate autonomy/on-call/culture signals, and spot early red flags before deep evaluation.
6. **Peer & adjacent employers:** look for comparable peers to Strong `active` companies in `IDEAL_COMPANIES.md` (never blacklisted ones) and inspect `search/sources.csv` (`kind = lead-board`) for promising employers not yet in the ledger.

Do **not** reject or skip a candidate merely because it has zero matching Staff/Principal openings today.

## 3. Pre-screen candidates before deep research

Before running company-specific research on any candidate:

1. **Blacklist check:** compare the candidate name (and known aliases/brands) against `BLACKLIST.md` per `references/privacy.md`. On a match, drop it immediately, increment `Blacklisted companies dropped`, send no queries about it, and write its name nowhere.
2. **Deduplication:** skip companies already in `IDEAL_COMPANIES.md` (`active` or `paused`). Also skip companies already marked `Not a fit` in a recent `evals/` or `company-hunt/` report, or already marked `skipped` or `reviewing` in `POTENTIAL_COMPANIES.md`, unless the operator asked to revisit them or material criteria changed.
3. **Quick profile screen:** drop obvious mismatches against excluded domains, excluded industries/business models, unacceptable locations/on-site-only mandates outside DFW, or `RED_FLAGS.md` dealbreakers (such as confirmed recent >=10% layoffs). Record non-blacklisted dropped candidates with a short reason for the report's "Dropped / Not a fit" table.

## 4. Evaluate top candidates on predictable fit

Select the most promising ~10–15 surviving candidates (prioritizing strong alignment with the Discovery brief and high-weight `SCORING.md` criteria). For each candidate, run **steps 1 to 4 of `references/eval.md`** without writing individual `evals/` reports or changing `IDEAL_COMPANIES.md` yet:

1. **Company culture, AI adoption & engineering practices:** check the company's engineering blog, handbook, careers site, and public statements for AI coding agent expectations/support, testing/code-review/CI/CD norms, engineer autonomy, and on-call culture.
2. **Work arrangement & Texas/DFW eligibility:** verify from the company's own careers/handbook pages (or current policies) whether it is remote-first and hires remote employees in Texas, or has a Dallas–Fort Worth engineering office.
3. **Financial stability & red-flag news:** verify public financials, profitability, or late-stage funding stability, and run about two web searches for `RED_FLAGS.md` signals (especially layoffs in the last 12 months with size/date, RTO mandates, lawsuits), recording links and dates.
4. **Employee review sites, compensation tier & employer ledgers:** check Glassdoor, Comparably, Indeed, Built In, Levels.fyi (target-level Staff/Principal pay predictability vs. `IDEAL_BENEFITS.md` floor), Blind, and public "Best Places to Work" ledgers (e.g., Built In, Glassdoor, Great Place to Work, Comparably, DFW local lists) per `references/review-sites.md`, using only directly opened public pages for verified values and recording `not checked` (with optional search-snippet context) where login/anti-bot gates block reading.
5. **Board URL for monitoring:** find and open the company's careers page or ATS board (`references/ats-hosts.md`) so `search` can monitor it later. Note any matching open roles today as optional context, **not** as a pass/fail requirement.
6. **Verdict, score & two-way fit:** apply `references/rubric.md` (**Strong fit**, **Possible fit**, or **Not a fit**), compute the company score if `SCORING.md` is set and in sync (`references/score.md`), and write two to three sentences tying the company specifically to the operator's resume background, `IDEAL_ROLES.md` focus/technologies, and `IDEAL_BENEFITS.md` expectations.

Drop every **Not a fit** candidate into the "Dropped / Not a fit" table with the deciding reason and source link.

## 5. Write the company-hunt report and `POTENTIAL_COMPANIES.md`

1. Write `DATA/company-hunt/COMPANY-HUNT-{yyyyMMdd-HHmmss}.md` from `templates/COMPANY_HUNT.md`. Never overwrite an earlier report.
   - Order **Recommended companies** as **Strong fit** first, then **Possible fit**.
   - Within each verdict, order by company score from high to low (unscored last), breaking ties by strength of predictable two-way profile alignment and financial/culture durability—**not** by current job opening count.
   - Mark each recommended company's `Ledger status` as `pending operator approval (at report time)`.
   - Record `Blacklisted companies dropped` as a count only; never name any blacklisted company anywhere.
2. Create or update `DATA/POTENTIAL_COMPANIES.md` from `templates/POTENTIAL_COMPANIES.md`:
   - If `DATA/POTENTIAL_COMPANIES.md` already exists, copy it to `DATA/.history/` first (`references/privacy.md`). Set `Last updated` to today (`YYYY-MM-DD`).
   - Upsert every newly evaluated **Strong fit** and **Possible fit** company with its Verdict, Score, a concrete 1–2 sentence **Why to look into it** tying company-level signals to the operator's profile/directives, verified **Board URL**, **Warnings / unknowns**, **Added** (`YYYY-MM-DD`), and **Hunt report** path.
   - For companies already present in `POTENTIAL_COMPANIES.md`, preserve existing operator-set `Status` (e.g., `reviewing`, `approved (...)`, `skipped`) and `Notes`, setting `Status` to `new` only for newly discovered entries. Never add `Not a fit` or blacklisted companies to `POTENTIAL_COMPANIES.md`.
   - Order rows: active recommendations (`new` / `reviewing`) first (**Strong fit** before **Possible fit**, highest score first), followed by already-dispositioned rows (`approved`, `skipped`).

## 6. Present in chat and wait for approval

Report concisely in chat:

1. Both `DATA/POTENTIAL_COMPANIES.md` and the `COMPANY-HUNT-...md` report path.
2. How many candidates were screened, how many were **Strong fit** / **Possible fit** / **Not a fit** (plus `Blacklisted companies dropped` count only).
3. A numbered list of the **Strong fit** and **Possible fit** recommendations with: company name, verdict, score (or why unscored), one-line "why it fits" tied to their profile/resume, verified board URL (and count of matching open roles as optional context), and any soft warning signs or key unknowns.
4. Ask which numbered companies the operator wants to **add to `IDEAL_COMPANIES.md`** (as `active`, or `paused`), **skip**, or **blacklist**.

Stop and wait for the operator's reply before writing to `IDEAL_COMPANIES.md`, `evals/`, or `BLACKLIST.md`.

## 7. Apply operator decisions

Once the operator replies:

1. **Approved additions (`active` or `paused`):**
   - For each approved company, write a full `DATA/evals/{company-slug}-{yyyyMMdd-HHmmss}.md` report (`eval` step 5 in `references/eval.md`) using the verified evidence gathered in this run, with `Ledger: added as active` (or `paused`).
   - Copy `IDEAL_COMPANIES.md` to `.history/` once for the batch (`references/privacy.md`), then append one row per approved company (`eval` step 6 in `references/eval.md`). Leave the `COMPANY-HUNT-...md` report unmodified (reports are never overwritten).
2. **Blacklist requests:** for any company the operator explicitly asks to blacklist, copy `BLACKLIST.md` to `.history/` first and add it with reason, today's date, and `Approved: yes` (`references/files.md`).
3. **Sync `POTENTIAL_COMPANIES.md`:** copy `POTENTIAL_COMPANIES.md` to `.history/` once for the batch (`references/privacy.md`), update `Last updated`, set `Status` to `approved (active)`, `approved (paused)`, or `skipped` for decided rows, and remove any row for a newly blacklisted company so no blacklisted name stays in `POTENTIAL_COMPANIES.md`.
4. Report what was written (`evals/` paths, ledger rows added, `POTENTIAL_COMPANIES.md` updates, and current `active` ledger total).
