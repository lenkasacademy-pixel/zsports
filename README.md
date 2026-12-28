# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 28 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 28 Dec 2026: delivery resumed and the account has quadrupled.**
The account spending limit that stopped everything in late September has been
raised or removed: lifetime spend is now **Rs 92,164.03** across 112 days, against
Rs 14,406.77 when this report was last cut. `STOP_REASON` is back to `None` and the
page's delivery-stop note has cleared itself.

**The account has moved on from the quiz.** Five new campaigns have appeared since
the last refresh, four of them a new product line:

| Campaign | Status | Spend | Result |
|---|---|---|---|
| Air Light - Rs 1000/day - Oct (Copy) | **ACTIVE** | Rs 38,684.35 | 92 purchases, Rs 420.48 each |
| Air Light - Rs 1000/day - Oct | PAUSED | Rs 21,613.12 | 31 purchases, Rs 697.20 |
| Air Light - Rs 1000/day - Oct (Copy 2) | PAUSED | Rs 8,898.50 | 17 purchases, Rs 523.44 |
| Dream - No AI Bat Test | PAUSED | Rs 2,948.04 | 1 purchase |
| Air Light - Bid Cap Rs 340/Rs 320 | PAUSED | Rs 209.65 | 2 purchases, Rs 104.83 |

Air Light alone is **Rs 69,405.62 and 142 purchases at Rs 488.77** - three quarters of
everything the account has ever spent, and the only line selling at scale. A fourth
group, `airlight`, was added to `GROUPS` for it; without it the biggest spender on the
account had nowhere to appear in the group breakdown.

**The quiz has not spent a rupee since 21 September** - 98 days dark, still exactly
Rs 6,692.70 and 1,019 leads, unchanged to the paisa across nine refreshes. All three
quiz campaigns are PAUSED. `DAILY`, `REELS`, `PLACE` and `AGE` are therefore
**unchanged**; only `DAILY` grew, with explicit zero rows out to `SNAP_DAY` so the
dark run is visible as data rather than as a gap.

**Z-Bat Clinic closed at Rs 10,135.73 for 11 sessions** (Rs 921.43 each) across both
campaigns; the Copy campaign spent Rs 837.52 in November and reported no result at all.
**Dream Bat is still the problem**: Rs 5,929.98 across its two campaigns for **2 sales**,
with 170 adds to cart behind them. The cart problem the quiz funnel had is still there
on a campaign that never touched the quiz.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All six
campaigns on account `1811409506889048` are now first-class: `CAMPS_ALL`,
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

**Nothing on the page is hand-written, and three places had drifted from that rule.**
The 28 Dec refresh found `ACCOUNT_SPEND` and `ALL_DAYS` baked as literal constants, the
masthead and the account table hard-coded to "6 campaigns"/"All six", and the
reached-column footnote naming `CAMPS_ALL[4]` and `[5]` by index to say one "was built
and never switched on" - no longer true, it spent Rs 837.52 in November. All four are now
derived from the arrays (`ACCOUNT_SPEND` sums `DAILY_ALL`, `ALL_DAYS` is every calendar
day from the first delivery day to `SNAP_DAY`, counts come from `CAMPS_ALL.length`, and
the footnote finds the never-on and no-result campaigns itself). Patching only the arrays
would have published four false statements.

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

**The 28-day cap leaves a permanent hole in `PIXEL`.** Event stats are retained for 28
days only, so 30 Sep - 1 Dec 2026 can never be retrieved. `PIXEL` therefore carries two
windows - 8-29 Sep (the quiz's own run) and 2-28 Dec - with nothing between them. Read
the series as two windows, not as a three-month outage; the shop was selling throughout,
as the Meta purchase counts in the account section show. **1 Dec is deliberately
excluded**: only 12 of its 24 IST hours fell inside the cap, so it would have read as a
half-empty day.

**The stamping offset moves with US daylight saving.** September's events were stamped
-07:00; from 1 Nov they are stamped -08:00. Bucketing on the local hour would have
shifted every December day by one. The rule is therefore expressed in UTC - an IST day D
is the 24 hourly buckets from (D-1) 19:00 UTC to D 18:00 UTC - which is exactly the
-07:00 12:00-to-11:00 window the September figures were built on, and is offset-proof.
A new `Search` event has started firing; it is **not** in `EV` and so is not on the page.
