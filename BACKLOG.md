# Backlog

Source of truth for priorities is Issue #1. This file mirrors it for the daily maintenance run.

## Rules for the maintenance run
- Never push to `main`. Work on a `claude/<topic>` branch and open a PR into `dev` (REST API: `gh api repos/nick0himself-tech/Ai-benchmark-lab/pulls`). The owner merges.
- Never spend money: no paid-model runs, no raising `JUDGE_BUDGET`, no changes to secrets or variables, no workflow dispatches.
- Answer keys must not become more exposed than they are now.
- Every site change: `node --check` on the page script, render at 390 px wide in headless Chrome, look at the screenshot.
- Report facts in PRs and issue comments: files, commands, results, limitations. No bare @mentions.

## Decisions
- 2026-11-25 (owner): the GitHub site (https://nick0himself-tech.github.io/Ai-benchmark-lab/) and `leaderboard.json` are the official results. The Claude artifact copy is the owner's private place for manual test runs and is not synced automatically; manual runs reach the leaderboard via Export / import → Copy JSON.

## Needs the owner
- [x] Add repository secret `OPENROUTER_API_KEY` (optionally a credit limit on the key at openrouter.ai).
- [ ] Decide: one-off $10 OpenRouter credit (raises the free cap from 50 to 1,000 requests/day).
- [x] Enable GitHub Pages (Settings → Pages → main / root).
- [x] Create a private repo (`ai-benchmark-core` exists).
- [ ] Fine-grained read token for it, saved as secret `CORE_TOKEN`.
- [x] Review and merge PR #2 (audit fixes) into `dev`, then `dev` into `main`.
- [ ] Merge the ops-fixes PR (`claude/ops-fixes`) into `dev`, then `dev` into `main`. It holds only the three fixes from #19, #20 and #21, without the feature PRs they were stacked on. Until it reaches `main`, judging stays stopped (`judgeSpend` $2.99 of $3 on paper, about $0.14 really spent) and each nightly run spends 4-8 h retrying withdrawn ScaleDown models.

## To do (in order; see Issue #1 for acceptance criteria)
- [ ] Follow up review comments on open PRs and on Issue #1 (from ChatGPT or the owner) before starting new work.
- [x] Advisor v2: evidence-strength label per recommendation (test count, verification level); score bands instead of exact % when fewer than 10 tests; "cheapest good-enough" pick (cheapest within 5 points of the best); access-mode filter (app / API / free tier / local).
- [x] Catalogue facts: script that fetches the OpenRouter model list into `catalog.json` (id, name, prices, context, free/paid, release date, fetched date, source URL); advisor shows price from it with the source.
- [x] Core set proposal: list ~50 existing objectively graded tests for the first vertical (coding + practical calculations), with gaps; post as a PR adding `core/PROPOSAL.md` (IDs and categories only, never answers).
- [ ] Repeatability: relay option `ATTEMPTS=3` for the core set, stored as passes out of 3, shown as "passed x/3".
- [ ] Feedback prompt on the advisor ("Did this help you decide? Yes / No"), counted anonymously; no accounts.
- [ ] Grow `judges/calibration.json` to about 20 items.
- [ ] Paid batch plan `PAID_PLAN.md`: 6–8 popular paid models, live OpenRouter prices, estimated cost of the core set each. Do not run.
- [ ] Private split, only after `CORE_TOKEN` exists.

## Deferred (Issue #1): Arena expansion, autonomous agent protocol work, nightly runs of paid models, subscriptions and payments. (Nightly free-model runs are on: $0, owner asked for the full free batch.)

## Log
- 2026-11-22: Matrix reading guide; relay daily-limit pause/resume; judge panel with $3 cap (pushed to main before the PR protocol).
- 2026-11-23: Audit posted to Issue #1; PR #2 (approval loophole, evidence labels, judge-injection guard, SOURCES.md, counts, nightly paused, CONTRIBUTING.md).
- 2026-11-23 (daily run): Fixed nightly library runs losing all answers: the Commit step failed on `git add submissions` when that folder did not exist (runs 45086543485 and 45104312898; 48 free answers for Ling 3.2 Flash were discarded). Same fix in test-model and score-submission workflows. Owner checklist updated.
- 2026-11-23 (daily run): Advisor v2: evidence label per recommendation (Strong / Moderate / Limited from relevant test count, share checked automatically, and how the run was produced); score bands when under 10 tests; "Cheapest good enough" card (cheapest known price within 5 points of the best; unknown prices never win); new "Free tier" access filter. Price still comes from measured run cost until `catalog.json` exists.
- 2026-11-24 (daily run): Catalogue facts: `scripts/catalog.mjs` + weekly workflow `catalog.yml` ($0, no key) write `catalog.json` from OpenRouter's public model list, limited to models we use (models.json, OpenRouter IDs in leaderboard runs, `CATALOG_IDS`). Advisor shows the API list price with source and fetch date, and estimates cost per answer from it when a run has no measured cost. Could not fetch OpenRouter from the maintenance sandbox, so `catalog.json` appears after the first workflow run; tested against a fixture.
- 2026-11-25 (daily run): Core set proposal `core/PROPOSAL.md`: 52 existing auto-graded items for coding + practical calculations (20 code with hidden tests, 24 numeric, 7 exact, 1 checker; no judge items), 10 alternates, coverage per item from the 4 current runs, and gaps (only JavaScript, few spreadsheet/VAT/unit items, code fixing is judge-graded, all items public). IDs and names only, no answers.
- 2026-12-19 (daily run): Health check: all runs green, but no PR merged since 25 Nov. Since at least 13 Dec every nightly free run spent about 4 h per withdrawn model retrying `scaledown/toolcall:free` and `scaledown/toolcall-fast:free` (HTTP 400 on every request; 8.4 h on 18 Dec), plus 70 min on the `~recursive/flint-latest:free` alias, so the other 10 models got about 15 s each before the shared daily limit. Judging has been stopped since 30 Nov. New PR `claude/ops-fixes` from `dev` carries only the fixes from #19, #20 and #21 (cherry-picked; relay conflict resolved by hand to drop the repeatability parts). Checked: `node --check` on all scripts; judge-spend correction on main's `leaderboard.json` gives $0.136 and is applied once; relay against a mock API: always-400 stops after 6 requests in 1 s with nothing stored, a 400 on every 4th request finishes normally (157 answers), daily-limit pause still stores 20 answers with the resume note; discovery with a stubbed model list skips both `~` aliases and fills 4 slots with real IDs. New model on main since 4 Dec: Meta Muse Ember 1.1 (free), 174 scored answers.
