# Unmaad Data Analysis

Sponsorship analytics and reporting for **Unmaad, IIM Bangalore's cultural fest, in Bengaluru**. The project takes one season of raw sponsorship data (180 brands, 369 outreach attempts, 58 deals), structures it into a single tested metrics layer, and turns it into KPI dashboards, written findings and a ranked, data-backed plan for the next season.

The headline KPI is **cash collected before the festival**, tracked as confirmed → invoiced → collected. In kind value is reported separately and never counted as cash.

**At a glance**

- **One source of truth.** Every number comes from one metrics engine ([lib/metrics.ts](lib/metrics.ts)). The dashboards, the natural language copilot, the reports, the tests and the eval runner all call it, so no two reports can disagree.
- **Point in time reporting.** Every view has an as of date, and no record dated after it leaks into the numbers.
- **Recommendation:** for Unmaad 2027 (26 to 28 Feb 2027), **₹24.8L cash collected before the fest in the base case and ₹51.6L in the stretch case**, against ₹16.8L in 2025. See [Recommendations](#recommendations-the-2027-plan).
- **Validated:** 53/53 metric, workflow and reporting tests · 30/30 copilot answers checked against the engine · 60/60 fields extracted correctly from 20 seeded calls. See [Validation](#validation-and-quality-checks).

---

## How this project maps to the role

| Responsibility | Where it shows in this project |
| --- | --- |
| **Support cross-functional teams with a high attention to detail** | Reporting serves the sponsorship team (pipeline, tasks), finance (invoices, collections, overdue) and leadership (forecast, pacing, plan). Every headline number is pinned by a unit tested checkpoint, and every tile shows where its data came from (`source`, `simulated` or `assumption`). |
| **Research, analyze, and document findings** | [Key findings](#key-findings-2025-season) from the 2025 data; [brand research](#brand-research) with cited sources for 210 real brands; every assumption written down in [Assumptions](#assumptions). |
| **Build, analyze, and communicate product metrics, KPIs, and reports** | A defined [KPI catalogue](#kpi-definitions) (funnel, win rate, pacing, days in stage, cash collected), a three level [forecast](#forecast), a "what changed between two dates" report and a scheduled morning brief. |
| **Design and develop reporting dashboards** | [Dashboards](#reporting-dashboards): command center, diagnosis, decision desk and collections tracker, all filterable by date, channel, owner and industry. |
| **Ensure data is organized and structured to support business needs** | An importer that joins on stable IDs and removes duplicates, versioned histories read as of a date, and an append only event store with a documented schema. See [Data pipeline and structure](#data-pipeline-and-structure). |
| **Maintain efficient and scalable reporting solutions** | One metrics engine reused by every view, settings driven thresholds (no redeploy to change a rule), local SQLite or hosted Postgres, scheduled automations and a regression suite. |
| **Recommend improvements to reporting environments and processes** | [Recommended improvements](#recommended-improvements-to-data-and-reporting): the data gaps found (no cash, spend, lost reason or renewal data) and what to capture so the next season can be measured properly. |
| **Translate complex data into meaningful insights for technical and non-technical stakeholders** | A plain language copilot that answers questions such as "Why are we behind?" with evidence, sample size and caveats; "how this was calculated" on every forecast; and this README's split between findings and methods. |
| **Analyze reporting requirements and recommend data-driven solutions** | A [prioritization framework](#prioritization-framework) that ranks strategies and reports by expected cash impact, and a direct link from each finding to the report built to act on it. |

**Contents:** [Key findings](#key-findings-2025-season) · [Recommendations](#recommendations-the-2027-plan) · [Recommended improvements](#recommended-improvements-to-data-and-reporting) · [Dashboards](#reporting-dashboards) · [KPI definitions](#kpi-definitions) · [Data pipeline](#data-pipeline-and-structure) · [Prioritization](#prioritization-framework) · [Assumptions](#assumptions) · [Validation](#validation-and-quality-checks) · [Quick start](#quick-start) · [Tools](#tools-used) · [Limitations](#known-limitations) · [Data sources](#data-sources)

---

## Key findings (2025 season)

Written for non-technical readers. All figures are as of festival eve, 11 Apr 2025, unless stated otherwise.

| Finding | Number | Report built to act on it |
| --- | --- | --- |
| Warm channels produced every confirmed deal | Warm: 48 attempts → 24 deals, ₹22.4L. Cold: 321 attempts → 0 deals | Campaign scorecard with scale/fix/stop verdicts |
| Cold deals stalled instead of closing or being marked lost | 26 open deals worth ₹14.4L, no stage change for 12 to 80 days (median about 42) | Stalled deal alerts |
| Qualified brands never became deals | 18 qualified brands with no deal | Leakage detector, money list |
| Deals were opened for brands that did not fit | 15 of 33 cold deals were on brands that were not qualified | Leakage detector (rule 4) |
| Cold follow ups produced nothing | About 165 second and third touches, 0 positive replies | Third cold touch warning |
| Deals slowed after the target rose | About 4 a week before 15 March, about 2 a week after, against about 2.8 needed | Pacing chart |
| Upselling was barely tried | 1 second deal out of 24 confirmed sponsors | Upsell suggestions |
| The dataset held no cash data | No invoices, payments or spend recorded | Collections tracker (on a simulated ledger) |
| Workload was lopsided | One owner held 126 of 180 brands | Owner workload report |

**Snapshot at 20 Mar 2025** (23 days before the festival): 19 of 28 target deals confirmed (₹16,60,000) and 31 deals open (₹20,20,000). 19 of the open deals had been stalled for more than 7 days (₹9,10,000), and 17 qualified brands had no deal, 12 of them from warm channels. The team needed 2.7 deals a week to reach the target.

**What this means:** the 2025 shortfall was not a lack of leads. Warm relationships converted at 50% while cold outreach converted at 0%, yet most effort went to cold outreach, and qualified brands and open deals were left unattended.

---

## Recommendations: the 2027 plan

One rule ranks every recommendation: **expected cash before the festival, discounted by how strong the evidence is and how long the cash takes to arrive.**

| Rank | Strategy | Base cash | Stretch cash | Evidence | Why it ranks here |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | Renew and upsell 2025 sponsors | ₹9.0L | ₹15.0L | 24 sponsors and the ₹1L average cash deal are observed; renewal rates (45% / 65%) are assumed | Known buyers who already paid once. Fastest and cheapest cash |
| 2 | Warm intro engine | ₹12.5L | ₹16.7L | 50% warm win rate is observed (48 attempts → 24 deals); 30 / 40 intros a season is assumed | Largest base cash and the strongest observed rate, but intros take time to generate |
| 3 | Leak recovery and stalled deal revival | ₹6.0L | ₹11.7L | Pools are observed (12 warm and 6 cold qualified brands with no deal, 26 stalled deals); recovery rates are assumed | Cheap, because the brands already qualified, but cold pools barely converted |
| 4 | Collections push | +₹1.6L | +₹4.4L | 2025 collection rate (84%) is simulated; 90% / 92% targets are assumed | No new deals; turns signed cash into collected cash at almost no cost |
| 5 | Anchor (title) sponsor | ₹0 | ₹12.0L | No ₹12L deal in 2025; value is assumed | One deal with no precedent, so stretch only |
| | Cold outreach | ₹0 | ₹0.8L | 321 cold attempts → 0 deals | Not funded. Capped at 100 test attempts |

### 2027 plan arithmetic

From [scripts/plan-model.mjs](scripts/plan-model.mjs) (`node scripts/plan-model.mjs` reprints it). Rates observed in 2025:

- Average cash deal: ₹20,00,000 ÷ 20 cash deals = **₹1,00,000**.
- Cash share of deals: 20 of 24 confirmed = **83%**.
- Warm win rate per attempt: 24 ÷ 48 = **50%**. Warm win rate per qualified brand: 24 ÷ 36 = **67%**. Cold: 0 ÷ 321 = **0%**.
- 2025 collection rate: ₹16,82,500 collected ÷ ₹20,00,000 confirmed cash = **84%** (simulated payments).

| Strategy | Deals formula | Base deals → cash | Stretch deals → cash |
| --- | --- | ---: | ---: |
| Renew and upsell | 24 sponsors × renewal rate (45% / 65%); cash × upsell (1.00 / 1.15) | 10.8 → ₹9.0L | 15.6 → ₹15.0L |
| Warm intro engine | intros (30 / 40) × 50% | 15.0 → ₹12.5L | 20.0 → ₹16.7L |
| Leak recovery | 12 warm × 67% × haircut (0.5 / 0.75) + 32 cold × (10% / 25%) | 7.2 → ₹6.0L | 14.0 → ₹11.7L |
| Anchor (title) sponsor | 0 / 1 deal at ₹12L | 0 → ₹0 | 1.0 → ₹12.0L |
| Capped cold test | 100 attempts × (0% / 1%) | 0 → ₹0 | 1.0 → ₹0.8L |
| **Total signed** | | **33.0 → ₹27.5L** | **51.6 → ₹56.1L** |
| Collected at the 2025 rate (84%) | | ₹23.1L | ₹47.2L |
| **Collected with the collections push** (90% / 92%) | | **₹24.8L** | **₹51.6L** |

The base case is 48% above 2025's ₹16.8L collected and covers the assumed ₹25L target almost exactly. The live season targets in the app (33 deals, 50 qualified, ₹25L) come from this base case.

---

## Recommended improvements to data and reporting

The analysis surfaced gaps in what the team records. Each gap limits a report today; capturing the data closes it.

| Gap found | Effect on reporting today | Recommended change |
| --- | --- | --- |
| No invoices or payments | Cash collected, the most important KPI, has to be simulated | Record invoices and payments against deal IDs; the collections tracker and schema are ready for them |
| No campaign spend | ROI by channel uses assumed budgets | Log one budget figure per campaign at launch |
| No lost reasons | Cannot say why deals were lost; the copilot declines the question | Make a lost reason required when a deal moves to lost (the pipeline board already asks for one) |
| No renewal history | Renewal rates in the plan are assumptions | Tag each confirmed sponsor's following season outcome |
| Deals stall without being closed | Open pipeline is overstated, so the forecast is too optimistic | Stall alerts with a threshold of max(7 days, 2 × the median for that stage), and a weekly review |
| Segments with few records | Small segments look precise but are not | Label any segment under 10 records *directional*, which the dashboards and copilot already do |
| Effort concentrated on one owner | Workload is hidden inside the pipeline | Owner workload report and rebalancing |

Further reporting improvements were judged and left out on purpose: ML lead scoring (58 deals is too few to train on), multitouch attribution (the data has no touch level spend) and LinkedIn scraping (consent and platform terms).

---

## Reporting dashboards

Every dashboard takes an as of date and filters (channel, owner, industry, campaign), and every tile carries a provenance tag.

- **Command center:** cash waterfall (confirmed → invoiced → collected), an in kind tile kept outside the cash total, days to the festival, a clickable brand funnel, targets vs actual using the target version in force on the as of date, a pacing chart, and a committed/base/stretch forecast with "how this was calculated".
- **Diagnosis:** campaign scorecard (RAG status, directional flags, ROI on assumed budgets), stalled deal alerts, a leakage detector with six rules, a report of what changed between two dates with the forecast change split by cause, a bottleneck finder and owner workload.
- **Decision desk:** scale/fix/stop verdicts with their evidence, a money list ranked by expected cash, a scenario planner (save and compare up to 3) and per stage deadline cutoffs.
- **Collections tracker:** invoices, payments and overdue amounts by sponsor.
- **Copilot:** a side panel on every page that answers questions in plain language using the same metrics engine. Every answer ends with its evidence, assumptions, sample size and missing data, and a number check flags any figure that did not come from the engine. Follow ups such as "now only LinkedIn" or "and a month earlier?" keep the previous date and filters.
- **Morning brief:** a scheduled daily summary of the numbers that moved and the work due.

**Example walkthrough (as of 20 Mar 2025):**
1. Ask the copilot "Why are we behind on partnerships?" It answers that 19 of 28 deals are confirmed with 23 days left, 2.7 deals a week are needed, 19 stalled deals are worth ₹9,10,000, and 17 qualified brands have no deal, 12 of them warm.
2. Ask "What should we do this week?" It recommends opening deals for the warm brands, following up the largest stalled deals and pausing campaigns with a *Stop* verdict.
3. Say "Do it." A preview card lists 18 actions. After you confirm, the deals and tasks appear and the leakage count drops.
4. Ask "Which of these sponsors will renew next year?" The copilot declines and names the data that would answer it.
5. Change a deal's stage on the board and ask step 1 again. The numbers move with the dashboard.

---

## KPI definitions

### As of rules
1. The cutoff is the selected date at 23:59:59 IST.
2. Brands, contacts, campaigns and deals count only if `created_at` ≤ cutoff. Interactions count only if `occurred_at` ≤ cutoff.
3. For histories (qualification, deal stage, targets), the engine takes each entity's latest version with `effective_at` ≤ cutoff. Versions are never added together.
4. Planned campaign dates are treated as plans, not evidence.
5. Invoices, payments, tasks and calls follow the same rule on their own timestamps.

### Funnel and metric definitions

| Metric | Definition |
| --- | --- |
| Contacted | Distinct brands with a first touch (`outreach_sent`, `introduction_received` or `web_inbound`) |
| Responded / positive | Distinct brands with a `replied` event / a `replied` event marked positive |
| Meeting held | Distinct brands with `meeting_held` |
| Qualified | Brands whose latest qualification is `qualified` |
| Deals | Opportunities created by the cutoff |
| Reached proposal | Deals whose history includes `proposal_sent`, `negotiating` or `partner_confirmed` |
| Confirmed | Latest stage `partner_confirmed`, valued at `confirmed_value_inr` |
| Open pipeline | Latest stage prospecting, contacted, proposal sent or negotiating, valued at `proposed_value_inr` |
| Invoiced | Invoices issued by the cutoff and not voided |
| **Cash collected (headline KPI)** | Payments received by the cutoff and before the festival starts |
| Overdue | Unpaid invoice amount with `due_at` before the cutoff |
| Win rate | Confirmed ÷ (confirmed + lost + withdrawn, plus still open at the festival) |
| Days in stage | Cutoff minus the latest version's `effective_at` |

### Forecast

```
P_win(s, g) = (W_sg + 1) / (N_sg + 2)          Laplace-smoothed win chance by stage s and channel group g
E_i         = V_i × c_i × P_win × P_time × P_pay
```
- V is the proposed value. c is 1 for cash and 0 for in kind.
- P_time is the share of past wins from that stage that confirmed within the days left, minus the payment lag.
- P_pay is the on time payment rate from settings.

The forecast has three levels:

- **Committed:** cash collected + unpaid invoices due before the festival × P_pay.
- **Base:** committed + ΣE across open deals.
- **Stretch:** base + the expected value of leaked qualified brands, valued at their group's win rate × average deal size.

As of 20 Mar 2025 the levels are: committed ₹6,38,000, base ₹10,08,076, stretch ₹18,62,212.

### Other rules
- **Pacing:** deals needed per week = (target minus confirmed) ÷ weeks left. Targets follow their version history: 40/20 at launch, then 55/28 from 15 March.
- **Stalled:** days in stage > max(7, 2 × the median days won deals spent in that stage).
- **Small samples:** any segment under 10 records is labelled *directional*, and the copilot says so.
- **Scale/fix/stop verdicts:** *Stop* means at least 40 attempts, 0 confirmed and under 10% positive replies. *Fix* means 0 confirmed but at least 10% positive replies. *Scale* means a win rate of 50% or more with at least 5 closed deals. As of 11 Apr 2025: Stop for Brand Discovery Email; Fix for Brand Leader LinkedIn and Past Conversation Revival; Scale for the three warm channels.
- **Bottleneck cash lost:** (benchmark rate minus actual rate) × brands entering the step × average cash deal × downstream win rate.
- **Deadline cutoff per stage:** festival date minus the median days won deals took from that stage to confirmed, minus the payment lag.

All thresholds, windows, rates and weights can be edited under **Settings**, and every report recalculates without a deploy.

---

## Data pipeline and structure

```bash
npm run import -- "/path/to/Sponsor Dataset.xlsx"   # rebuilds data/source.json
```

- **Import and cleaning.** The importer joins on stable IDs only and drops exact duplicate rows (3 interactions, 1 qualification row and 2 opportunity history rows in the 2025 file). If the same ID appears with a different payload, the import stops before writing anything. Timestamps are stored in Asia/Kolkata. Details and row counts: [data/README.md](data/README.md).
- **Versioned histories.** Qualification, deal stage and target changes are stored as versions with `effective_at`, so any past date can be reported exactly as it stood.
- **Simulated tables, clearly labelled.** Invoices, payments, budgets and the 2027 season are generated deterministically from [lib/metrics-seed.ts](lib/metrics-seed.ts) and tagged `simulated` or `assumption`.
- **Append only storage.** Writes go to a `growth_events` table through `append_growth_event`, which only the server key can execute ([supabase/schema.sql](supabase/schema.sql)). Snapshots are rebuilt from the source data plus events for any as of date, so earlier reports never change.
- **Local and hosted stores stay in sync.** Locally the store is SQLite (`node:sqlite`); hosted, it is Supabase Postgres. `npm run db:sync` copies missing events in either direction and checks that both stores are identical.

| Path | What it holds |
| --- | --- |
| [lib/metrics.ts](lib/metrics.ts) | The metrics engine: snapshot, funnel, cash, pacing, forecast, stalled, leakage, verdicts |
| [lib/decision.ts](lib/decision.ts) | What changed, bottlenecks, scenarios, deadlines, prospect scoring |
| [lib/workspace.ts](lib/workspace.ts), [lib/growth-actions.ts](lib/growth-actions.ts) | Commands that write events, plus automations |
| [lib/assistant.ts](lib/assistant.ts), [lib/gemini-copilot.ts](lib/gemini-copilot.ts) | Copilot tools, question context, local engine and Gemini tool loop |
| [scripts/](scripts) | Importer, brand mapping, plan model, eval runner, database setup and sync |
| [components/](components) | Dashboard pages |

---

## Brand research

The provided 2025 dataset uses fictional brand names. To make the analysis concrete, each of its 180 brands is mapped to a **real brand**, using a reproducible method (`npm run map-brands`):

1. **Register.** 210 real brands that suit a Bengaluru youth fest ([data/real-brands.json](data/real-brands.json)). 24 have verified fest sponsor evidence:
   - past Unmaad sponsors: Realme, Skullcandy, LG, Sparx, Kajaria, JSW, Pepsi, Nestlé, Swiggy, Hero MotoCorp, SBI, Amazon Pay ([Unmaad on KnowAFest](https://www.knowafest.com/explore/events/2022/01/2405-unmaad-22-iim-bangalore-cultural-festival-bengaluru));
   - Coca-Cola, Unmaad 2023 ([InsideIIM](https://insideiim.com/unmaad-2023-iim-bangalores-cultural-festival));
   - peer fest sponsors: OnePlus, Nivea, Oreo, LinkedIn, Colgate, Parle, Canara Bank, PVR, Levi's ([Mood Indigo](https://en.wikipedia.org/wiki/Mood_Indigo_(festival))), TECNO ([Rendezvous 2023](https://www.fonearena.com/blog/?p=387615)) and Eze Perfumes ([Mood Indigo 2023](https://fashionvaluechain.com/eze-perfumes-elevates-senses-as-title-sponsor-of-vogue-scented-by-partner-of-mood-indigo-iit-bombays-asias-largest-college-festival)).
2. **Relevance score (0 to 100)** = fest evidence (Unmaad 50, peer fest 35, none 0) + youth fit (10 to 30) + Bengaluru presence (5 to 20). Youth fit and Bengaluru presence are judgement calls, labelled as assumptions.
3. **Position.** Each dataset brand is ranked by where it ended 2025: confirmed › open late › open early › lost › qualified with no deal › replied › no reply.
4. **Match.** Within each industry, the nth best position gets the nth most relevant real brand ([data/brand-map.json](data/brand-map.json)). Verified fest sponsors hold 14 of the 24 confirmed slots.

**What stays unchanged:** only names change; every ID, stage, value and date is as provided, and every checkpoint test still passes. Original names remain searchable aliases. Contacts are shown by role, never as real people. Every 2025 outcome is the dataset's fictional record, not something the real company did. Alcohol, tobacco and betting brands are excluded.

---

## Prioritization framework

The same rule (expected cash before the festival, discounted by evidence and time to cash) is applied at three levels.

**1. Strategies.** Each is scored on cash impact (from the plan model), evidence (observed rates rank above assumed ones), time to cash (existing relationships beat new ones) and cost and risk (single deal or unproven channel strategies rank lower). The result is the [ranked plan](#recommendations-the-2027-plan).

**2. Reports and features.** Built in order of how directly they move cash collected:
- **First:** the dashboards and one trusted metrics engine, because nothing else can be measured without them.
- **Next:** reports that act on the largest findings: verdicts (warm channels won every deal), stall alerts (deals froze) and the leakage detector (qualified brands leaked).
- **Later:** pipeline growth for the next season (prospect scoring, warm intro tracking, sponsorship inventory). Valuable, but it pays out later.

**3. Daily work.** The app ranks individual records with the same rule:

| Where | What it ranks | Ordering |
| --- | --- | --- |
| Money list | Open deals and qualified brands with no deal | Expected cash, highest first (forecast E_i for deals; channel win rate × average deal size for brands) |
| Weekly action plan | Actions confirmed in one batch | 1) open deals for warm qualified brands, 2) follow up the 5 largest stalled deals, 3) pause *Stop* campaigns |
| Stalled deal alerts | Deals past their threshold | Value, then days in stage |
| Bottleneck finder | Funnel steps below the benchmark season | Cash lost (formula in [Other rules](#other-rules)) |
| Prospect scoring | New companies | 0.4 fit + 0.4 warmth + 0.2 timing, after excluding opted out prospects and category conflicts |

---

## Assumptions

Each assumption carries the same tag in the app.

| Assumption | Default | Tag |
| --- | --- | --- |
| 2025 brands, contacts, campaigns, interactions, deals and targets | Workbook rows, unchanged | source |
| Invoice milestones | 50% on confirmation, due in 15 days; 50% due 7 days before the festival | simulated |
| Payment behaviour | 80% on time, 15% up to 10 days late, 5% unpaid at the festival | simulated |
| Cash target | ₹25,00,000 (the workbook has no rupee target) | assumption |
| Campaign budgets | One figure per campaign, ₹12,000 to ₹40,000; ROI is labelled assumed | assumption |
| Owner capacity (hours a week) | Per owner, in `team_members` | simulated |
| Live season | Unmaad 2027, 26 to 28 Feb 2027; 72 real brands, simulated outcomes; targets from the base plan | simulated |
| Real brand relevance scores | Youth fit 10 to 30, Bengaluru presence 5 to 20 | assumption |
| 2027 plan rates | Renewal 45% / 65%, leak recovery haircuts, 30 / 40 warm intros, one ₹12L title deal (stretch) | assumption |
| Prospect scoring weights | 0.4 fit + 0.4 warmth + 0.2 timing | assumption |
| Package prices | ₹25K, ₹40K, ₹55K, ₹90K and ₹1.1L tiers, from 2025 price clusters | assumption |

---

## Validation and quality checks

| Suite | Command | Latest |
| --- | --- | --- |
| Metric checkpoints, no future data leakage, dedupe, append only storage, decision desk, prospect routing, custom rules, filters and question parsing | `npm test` | 53 / 53 passing |
| Copilot eval: 10 lookup, 6 calculation, 5 diagnosis, 4 follow up, 5 should decline | `npm run eval` | **30 / 30** on the local engine |
| Call extraction on 20 seeded calls (interest, decision maker, objection) | part of `npm test` | **60 / 60 fields** |

**Checkpoints** (asserted in [tests/metrics.test.ts](tests/metrics.test.ts)):

| As of | Qualified (target) | Confirmed (target) | Confirmed value | Open pipeline |
| --- | --- | --- | ---: | ---: |
| 15 Feb 2025 | 24 (40) | 2 (20) | ₹1,70,000 | 17 deals, ₹11,55,000 |
| 15 Mar 2025 | 55 (55) | 17 (28) | ₹15,05,000 | 30 deals, ₹18,90,000 |
| 20 Mar 2025 | 58 (55) | 19 (28) | ₹16,60,000 | 31 deals, ₹20,20,000 |
| 11 Apr 2025 | 60 (55) | 24 (28) | ₹22,40,000 (₹20,00,000 cash + ₹2,40,000 in kind) | 26 deals, ₹14,40,000 |

Also checked as of 11 Apr 2025, with rule windows set to 0: 18 qualified brands with no deal, 15 deals on unqualified brands and 26 stalled deals.

How to read these:
- **Expected values are computed, not typed.** Eval cases compute their expected answers from the metrics engine at run time, so the set stays valid when the data changes. Results go to [data/eval-report.json](data/eval-report.json).
- **The eval used the local engine.** With `GEMINI_API_KEY` set, the same runner tests the Gemini tool loop; that run has not been recorded.
- **The 60/60 extraction score uses scripted transcripts.** It is a regression test for the extraction pipeline, not a measure of model accuracy on free conversation.

---

## Other modules

- **Workflow automation:** a positive reply creates a "book meeting" task; a confirmed deal creates "ask for 2 intros" and "upsell" tasks; a third cold touch warns the user. A rule builder in Settings lets non-technical users add their own trigger → task rules.
- **Pipeline management:** drag and drop pipeline board (a lost deal asks for a reason, a confirmed deal asks for a value), brand pages, campaign manager and task lists by owner.
- **AI call assistant:** an in app assistant for warm contacts only (payment reminders, stalled deals, inbound leads). Every call opens with an AI disclosure; it runs only for consenting, allowlisted contacts, with daily limits and an instant opt out. Each extracted field must quote the transcript, and every change waits for a person to confirm it.

---

## Quick start

**Prerequisites:** Node.js 22.13 or newer (storage and tests use the built in `node:sqlite`), npm, and Python 3 only to reimport the workbook.

```bash
npm install
npm run dev          # http://localhost:3000, local SQLite storage, no keys needed
npm test             # metric checkpoints, no leakage, append only history
npm run eval         # copilot eval set; writes data/eval-report.json
```

With no keys set, the app runs fully offline: the copilot uses a deterministic local engine over the same metrics. Add a Gemini key to switch on the Gemini copilot and the call assistant.

### Environment variables

| Variable | Needed for | Default |
| --- | --- | --- |
| `GEMINI_API_KEY` | Gemini copilot, call assistant, voice | unset → local engine |
| `GEMINI_TEXT_MODEL`, `GEMINI_LIGHT_MODEL`, `GEMINI_LIVE_MODEL`, `GEMINI_CALL_MODEL`, `GEMINI_FALLBACK_MODELS`, `GEMINI_TTS_MODEL`, `GEMINI_TTS_VOICE` | Model overrides | see [.env.example](.env.example) |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Hosted persistence (required on Vercel) | unset → `.local/growth.sqlite` |
| `SUPABASE_DB_URL` | `npm run db:init` only | unset |
| `CRON_SECRET` | Hourly automations and the morning brief ([vercel.json](vercel.json)) | unset → cron disabled |
| `CAMPUSFEST_DATA_DIR` | Point local storage elsewhere (tests and evals use a temp dir) | `.local/` |

### Deploying

1. Create a Supabase project and run `npm run db:init` with `SUPABASE_DB_URL` set. It installs [supabase/schema.sql](supabase/schema.sql) and [supabase/call-privacy.sql](supabase/call-privacy.sql) and checks that only the server key can read or write.
2. Set `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` and, for AI features, `GEMINI_API_KEY` in the host's environment settings.
3. **Netlify:** connect the repo; [netlify.toml](netlify.toml) is included. **Vercel:** connect the repo and set `CRON_SECRET` to enable scheduled automations.

To reset a local workspace, stop the server and delete `.local/`.

---

## Tools used

| Area | Tools |
| --- | --- |
| Analysis and data | TypeScript metrics engine, Python 3 (workbook importer), SQL (Supabase Postgres, SQLite), papaparse (CSV import) |
| Dashboards and visualization | Next.js 16 (App Router), React 19, Recharts, TanStack Table, Tailwind CSS 4 |
| AI | Google Gemini through `@google/genai` for the natural language copilot and call assistant |
| Testing and validation | Vitest, tsx (eval runner), Playwright (headless browser checks of the walkthroughs) |
| Hosting and scheduling | Netlify or Vercel, Vercel Cron |

**Credits:** Button, Badge and Card UI components from [Tastemaker](https://github.com/codeswithroh/tastemaker) (licence in [licenses/tastemaker.txt](licenses/tastemaker.txt)); hero photograph by Nicolás Flor on Unsplash ([credits](public/images/CREDITS.md)).

---

## Known limitations

- **Cash is simulated.** There are no bank receipts; invoices and payments come from the documented assumptions.
- **ROI uses assumed budgets**, because the dataset has no spend.
- **Findings show association, not cause.** The dataset has no sponsor budgets, no lost reasons and no renewal history, and the copilot declines questions that need them.
- **The 2027 plan rests on assumed rates.** Renewal, intro volume, recovery haircuts and the title deal are assumptions; only the 2025 conversion rates are observed.
- **The local copilot engine is pattern based.** It covers the metric families in the eval set; freeform questions outside them need a Gemini key.
- **Supabase is required when hosted**, because local SQLite does not persist on serverless platforms.
- **Scheduled automations run only on Vercel Cron.** On Netlify they run only if something calls `/api/cron` with `Authorization: Bearer $CRON_SECRET`.

---

## Data sources

| Source | Used for | Tag in app |
| --- | --- | --- |
| `Sponsor_Dataset.xlsx` (provided sample workbook; brands marked fictional) | All 2025 brands, contacts, campaigns, interactions, deals and targets (row counts in [data/README.md](data/README.md)) | source |
| [lib/metrics-seed.ts](lib/metrics-seed.ts) (deterministic generator) | Invoices, payments, campaign budgets and the Unmaad 2027 season | simulated / assumption |
| [data/real-brands.json](data/real-brands.json) | 210 real brands with relevance scores and fest sponsor evidence | source (evidence) / assumption (scores) |
| [KnowAFest: Unmaad 2022](https://www.knowafest.com/explore/events/2022/01/2405-unmaad-22-iim-bangalore-cultural-festival-bengaluru), [InsideIIM: Unmaad 2023](https://insideiim.com/unmaad-2023-iim-bangalores-cultural-festival) | Past Unmaad sponsors | source |
| [Mood Indigo (Wikipedia)](https://en.wikipedia.org/wiki/Mood_Indigo_(festival)), [Rendezvous 2023 (FoneArena)](https://www.fonearena.com/blog/?p=387615), [Eze Perfumes at Mood Indigo 2023](https://fashionvaluechain.com/eze-perfumes-elevates-senses-as-title-sponsor-of-vogue-scented-by-partner-of-mood-indigo-iit-bombays-asias-largest-college-festival) | Peer fest sponsors | source |

The 2025 workbook's own event row is "CampusFest 2025" (12 to 13 Apr 2025), marked fictional. It is not real Unmaad 2025 data.
