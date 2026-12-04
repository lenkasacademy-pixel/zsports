# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 4 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 4 Dec 2026: the account is serving again, but the quiz is not.**
The account spending limit that stopped everything on 26 September no longer bites — delivery
resumed on 1 October and lifetime spend has gone from ₹14,406.77 to **₹66,972.58** across
**11 campaigns** and 72 delivering days. `STOP_REASON` is now `null`, and the page works the
rest out for itself: with an ACTIVE campaign serving on the snapshot day it prints no stop
note at all.

**The quiz has not spent since 21 September — 74 days.** It is still at exactly
₹6,692.70 and 1,019 leads, so `DAILY`, `REELS`, `PLACE` and `AGE` are unchanged and were
left alone rather than re-pulled. `DAILY` now carries explicit zero rows out to `SNAP_DAY`
so the invariant holds; the long flat tail on the quiz day chart is the point.

**The account now sells four things, not three.** A new `airlight` group covers the four
*Air Light* campaigns, which have become the account's main line:

| Group | Spend | Result | Each |
|---|---|---|---|
| Air Light bat | ₹44,214.17 | 82 sales | **₹539.20** |
| Z-Bat Clinic | ₹10,135.73 | 11 ₹199 sessions | ₹921.43 |
| AI Bat Fit Quiz | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat | ₹5,929.98 | 2 sales | ₹2,964.99 |

Non-quiz spend is now **₹60,279.88** against the quiz's ₹6,692.70 — the quiz is a tenth of
what the account is doing, so the quiz-only sections below describe a smaller and smaller
slice of it. Worth saying to the client rather than letting the page look like a quiz report.

**Dream Bat's cart problem finally broke a sentence.** The old account note named two
campaigns by index and asserted Dream Bat had no sale; it has one now, and the sentence
rendered as "and Dream Bat · Direct sales has ." It is computed now — which campaigns have
no result, and why, is derived from the data. The table footer that read "All six" is
derived too. **Do not hand-write campaign counts or campaign names into prose.**

## The store pixel has a hole in it, and it cannot be filled

`ads_get_dataset_stats` will not go back more than **28 days**. This report was last
refreshed on 29 September and next on 4 December, so **1 October to 6 November is gone for
good** — 29 days with no pixel rows, and no way to recover them. `PIXEL` jumps from
2026-09-29 to 2026-11-07. **Refresh this report at least every 28 days or the pixel series
loses another stretch permanently.**

Two things about the pull itself:

- **The event stamps moved from −07:00 to −08:00** when US daylight saving ended on
  1 November 2026. A rule hard-coded to −07:00 would silently shift every day by an hour.
  Parse the offset the stamp carries and bucket on the instant: an IST day D is the hourly
  buckets whose UTC instant plus 5 hours falls on D, which reproduces the documented
  “(D−1) 12:00 through D 11:00 at −07:00” rule exactly and survives the next DST change.
- The event is called **`BatFitStarted`**, not `BatFitStart`. It maps to `BFS`.
- A new event, **`Search`** (3 events), is not in `EV` and was deliberately not added:
  adding a column to `EV` changes the width of every `PIXEL` row, including the historical
  ones that can no longer be rebuilt.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every
campaign on account `1811409506889048` is first-class — eleven of them as at 4 Dec 2026: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.

**Leads and purchases are never blended.** The account sells three different
things — quiz leads, ₹199 clinic sessions, and bats — so each group is priced in
its own currency and there is deliberately no single account-wide "cost per
result". `CAMPS_ALL[i][5]` says which result kind a campaign reports.

**Reach is carried, not derived.** `CAMPS_ALL[i][6]` is Meta's own de-duplicated
lifetime reach per campaign. It can never be obtained by adding the day rows up,
so the account table shows it per campaign and leaves the total blank.

The quiz keeps its own sections below the account view, because it is the only
funnel on the account with site events behind it — the placement, age and pixel
breakdowns exist for the quiz and nothing else. Those arrays (`DAILY`, `ADS`,
`PLACE`, `AGE`, `H`) stay quiz-only and are unchanged.

**The page detects a delivery stop on its own.** If every ACTIVE campaign serves
nothing on the trailing days, the account section says so, names the budget those
campaigns are still carrying, and gives Meta's own reason when `STOP_REASON` is
set (otherwise it points at the payment method). It is computed
from `CAMPS_ALL` status and `DAILY_ALL`, so it clears itself when delivery
resumes — do not hand-write or hand-remove that note. Explicit zero rows are
added to `DAILY_ALL` for live campaigns on dead days so the stop is visible as
data rather than as a gap.

**What the builder asserts before writing the file:** for every campaign, its day
rows and its ad rows must agree on spend, impressions, link clicks, page views,
adds to cart, purchases and leads; and the three quiz campaigns in `DAILY_ALL`
must reconcile against the quiz-only `DAILY` on both spend and leads. Reach is
excluded from these checks on purpose.

**Two tolerances the 4 Dec 2026 refresh had to allow, both on the live campaign:**

- Ad-level and day-level reads of the same campaign drift while it is still serving. On
  *Air Light · Purchase (Copy)* the day rows read ₹13,492.90 / 73,780 impressions against
  ₹13,477.28 / 73,676 from the ad rows — ₹15.62 and 104 impressions, 0.1%, the part-day
  accruing between two calls minutes apart. Everything paused agrees to the paisa.
- `ACCOUNT_SPEND` is the sum of `DAILY_ALL`, not the sum of Meta's own campaign lifetime
  headers, because the table footer has to add up to the column above it. On this refresh
  the live campaign's lifetime header read ₹13,481.21 against ₹13,492.90 from its day rows
  — ₹11.69, the same part-day accrual. Every paused campaign's header matches its day rows
  to the paisa.
- Result counts can differ by a few between the ad-level and day-level reads even on a
  paused campaign: adds to cart were +4 and +10 on two campaigns, leads +1 on two. These
  are Meta re-attributing, not a dropped row; the spend and impressions still match exactly.

**A campaign-level pull can miss the part-day the account series already has.** On this
refresh the campaign call returned no 4 December row for the live campaign while the account
call reported ₹12.35 on 77 impressions for it, and a re-pull minutes later gave ₹19.80 on
127. Without the re-pull the page would have printed a delivery-stop note that was not
true. **Always check the live campaigns against the account's own `SNAP_DAY` row.**

## Shape

`index.html` is a **single self-contained file**. Figures live in flat arrays in
the `<script>` block at the bottom; everything above them — every table, every
bar, **and every sentence** — is rendered from those arrays at load time. Nothing
calls the network. There is no build step and no separate internal version.

This is the same shape as the Elixir Creative Ledger and the O2 / Halcyon calls
reports, and it is what makes the page safe to refresh automatically: no prose
goes stale when a day is added, because no prose is written by hand.

## Refreshing it

Patch the arrays, nothing else:

| Array | Row shape |
|---|---|
| `DAILY` | `[date, spend, impressions, lpv, cart adds, leads]`, one per day |
| `REELS` | `[creative, spend, impressions, lpv, cart adds, leads, [campaign indexes]]`, sorted by spend desc |
| `PLACE` | `[platform, position, spend, impressions, lpv, leads]` |
| `AGE` | `[band, gender, spend, impressions, lpv, leads]` |
| `PIXEL` | `[date, ...counts in EV order]` — `EV` names the events |
| `SNAP_DAY` | the still-running day; `SNAP_TS` the snapshot stamp |

**The last `DAILY` row must be `SNAP_DAY`.** The page treats that day as still
accruing: it is shown separately, labelled "so far", and excluded from every
headline total and from the blended cost per lead. That is the guard against
Meta's ~48h revisions — a part-day must never set a headline number.

### Checks that must pass before publishing

- `REELS` totals equal `DAILY` totals on spend, impressions **and** leads.
- `AGE` totals equal `DAILY` totals on spend and leads.
- `PLACE` matches `DAILY` exactly on leads; a few rupees of spend drift is
  Meta's own breakdown rounding and is reported on the page (`PLACE_DRIFT`).

### Store pixel

Pull with `ads_get_dataset_stats`, `aggregation: "event"`, unix
`start_time`/`end_time`; max lookback 28 days. Events are stamped **−07:00**, and
an IST day D is the 24 buckets from (D−1) 12:00 through D 11:00. These counts
cover all site traffic, not only visitors from ads, so they run ahead of the Meta
lead count — the page says so.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
