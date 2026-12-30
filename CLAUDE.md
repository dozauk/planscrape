# planscrape: project memory

Scrapes planning decisions from Tunbridge Wells (TW), Sevenoaks and Wealden daily, stores them in
SQLite, classifies them with Claude, publishes a dashboard to GitHub Pages, and emails a weekly digest.
The goal is finding leads: high-priority, approved applications.

Module map, data flow and schema: `ARCHITECTURE.md`. Runner, secrets and NAS setup: `DEPLOYMENT.md`.
This file holds what those don't: the lessons behind the code, mostly distilled from git history
(seeded 2026-12-30). Commit messages here explain root causes, so use `git log -S` before changing
odd-looking code, and keep writing them that way.

This repo is public. Never commit secrets, recipient addresses or the classification prompt
(it lives in the `CLASSIFICATION_PROMPT` secret, or in gitignored `prompt.txt` locally).

## Commands

- `npm ci`, then `npx tsc --noEmit`: the only automated check; there are no tests or linter.
- `npm start`: full scrape, writes `planscrape.db` and `web-output/index.html`. Hits the live council sites.
- `npm run preview`: renders the digest from the local DB without sending. Use this for email changes.
- `npm run start:digest`: **sends real email** if `RESEND_API_KEY` and `EMAIL_TO` are set.
- `npx ts-node src/check-suffixes.ts`: lists the application-type codes each Idox portal currently uses.
- Backfill: run the Daily Planning Scrape workflow with `days_back`, or set `DAYS_BACK` locally.

Scraping needs a residential IP: Sevenoaks blocks cloud IP ranges, so expect it to fail from a cloud
session. Verify scraper changes through the self-hosted runner or a local machine.

## Scraper lessons

Shared
- Filter by reference suffix before fetching details or classifying. TW and Sevenoaks use different
  codes for the same thing (`FULL` and `FUL`). A missing code silently drops applications.
- Zero results is only a warning and the run stays green. Sevenoaks returned 0 from late May to 9 June
  2026 this way. Check the `Found N applications` log lines, not just the run status.
- `getDecidedApplications()` lets repeat runs skip detail pages. This is what keeps us under the rate
  limit, so don't bypass it. Side effect: appeal data on an already-decided application is never refreshed.
- Retries relaunch the browser, because stale browser state made repeat attempts fail.

Idox (`src/scrapers/idox.ts`, TW and Sevenoaks)
- Keep the 3 s delay between detail pages. A 429 gets one 30 s backoff; a second one abandons the
  remaining detail pages, which are picked up on the next run.
- `noWaitAfter: true` on the search click is deliberate: the recaptcha-submit button starts a navigation
  that never resolves headless.
- ArcGIS and `/portal/sharing/` requests are blocked because TW's embedded map cancels pagination clicks.
- `metaInfo` is pipe-separated on TW and newline-separated on Sevenoaks. Sevenoaks status is in
  `.badge-status`, which TW lacks, hence the 500 ms timeout.
- A single match skips the list and redirects to the detail page (`#simpleDetailsTable`).
- Searches are by whole week: `ceil(DAYS_BACK / 7)` dropdown entries, including the current partial week.

Wealden (`src/scrapers/wealden.ts`)
- Search URL dates are US format (MM/dd/yyyy); dates shown on the page are dd/MM/yyyy.
- Paginate by clicking through `page.evaluate` and waiting for `/Search/ResultsPage`. Going directly to
  the next-page URL loses the session.
- Read table rows in a single `page.evaluate`; separate locator calls race with AJAX updates.
- Decision date comes from results column 5. Merge detail data with `??` so it isn't overwritten.

## Workflow and runner lessons

- Don't switch to `actions/checkout`: the NAS kernel (4.4) lacks `getrandom()`, which breaks git. The
  workflows download a tarball instead.
- Keep `playwright install --with-deps chromium` in the daily workflow. Relying on libraries baked into
  the runner image broke when the Playwright versions drifted apart (September 2026).
- Runner auto-update stays off (`DISABLE_AUTO_UPDATE`), since in-container updates break it. The weekly
  image rebuild keeps it current. `synowebapi` stops the container so DSM doesn't send a crash alert.
- The database exists only as the `planscrape-db` artifact, and artifacts over 7 days old are deleted
  each run. If none is found, the scrape starts an empty database.
- If any council fails, `npm start` exits 1 and the Pages deploy is skipped, so the dashboard goes stale
  for all three. The DB artifact is still uploaded.
- Pages deploys only from `master`. A manual run on another branch still uploads the shared DB artifact.
- GitHub disables scheduled workflows in public repos after 60 days without repo activity. Re-enable
  from the Actions tab.
- The digest needs both `ANTHROPIC_API_KEY` and `CLASSIFICATION_PROMPT`, though it makes no API calls:
  `isClassificationEnabled()` checks both, and without them the high/medium filter is silently skipped.
- Windows: scrape 14 days, dashboard 30, digest 7, DB retention 90.

## Known issues (as of 2026-12-30; delete when fixed)

- **Weekly Digest Email is disabled** (`disabled_inactivity`). Last run: 2026-08-17.
