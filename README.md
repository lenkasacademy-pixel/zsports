# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep 2026 to date, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 29 Nov 2026, 8:25 am IST: the account spending limit is long gone,
the account has spent 4.5x what it had in September, and the whole story is now a
bat called Air Light.** Lifetime spend is **Rs 65,254.35** across 83 days and
**11 campaigns** have delivered (it was Rs 14,406.77 and 6 in September). Delivery
resumed on 1 October and ran, with gaps, through 28 November.

`STOP_REASON` is now `null`: Meta reports the one ACTIVE campaign as delivering
with no blocking substatus. The September `account_spend_limit_reached` condition
is cleared and should not be re-asserted.

**But delivery has gone thin in the last three days, and it is a bidding problem,
not a block.** `Air Light · Purchase · Copy 2` — the account's main spender at
Rs 8,898.50 over 21-26 Nov — was **paused on 26 Nov at 07:13**. That left only
`Air Light · Purchase · Copy` live, on a *Cost per result goal* bid strategy with
Rs 1,500/day, and it is not winning auctions at its goal: **Rs 175.42 on the 27th,
Rs 1.04 on the 28th, nothing yet on the 29th.** The page works this out from
`CAMPS_ALL` status and `DAILY_ALL` and says it in its own words — do not hand-write
it. If the client wants volume back, either un-pause Copy 2 or loosen the cost goal
on Copy.

## Air Light is now the account

| Campaign | Spend | Purchases | Cost per purchase | Days |
|---|---|---|---|---|
| `Air Light · Purchase · Oct` | Rs 21,613.12 | 31 | Rs 697.20 | 27 |
| `Air Light · Purchase · Copy` (live) | Rs 11,774.67 | 29 | **Rs 406.02** | 12 |
| `Air Light · Purchase · Copy 2` | Rs 8,898.50 | 17 | Rs 523.44 | 6 |
| `Air Light · Bid Cap Test Rs 340/Rs 320` | Rs 209.65 | 2 | Rs 104.83 | 3 |
| **Air Light, all four** | **Rs 42,495.94** | **79** | **Rs 537.92** | |

**`Copy` is the best real performer at Rs 406.02 a sale** — 42% cheaper than the
original October campaign on a third of the spend. The bid-cap test reads Rs 104.83
but that is two purchases on Rs 210 across three days; it is a hint to re-run at
size, not a result.

**Air Light alone is 65% of everything this account has ever spent.** By creative,
`Air Light - Hook1` carries it: Rs 34,451.26 across the four campaigns against
Rs 6,333.61 for Hook3 and under Rs 1,000 each for Hooks 2, 4 and 5.

## The other three product lines

| Line | Spend | Result | Each |
|---|---|---|---|
| Z-Bat Clinic (Rs 199 sessions) | Rs 10,135.73 | 11 sessions | Rs 921.43 |
| AI Bat Fit Quiz | Rs 6,692.70 | 1,019 leads | Rs 6.57 |
| Dream Bat (both campaigns) | Rs 5,929.98 | **2 sales** | Rs 2,964.99 |

**Dream Bat is still the thing to stop.** Across `Dream Bat · Direct sales` and
the October `Dream · No AI Bat Test` it has taken **Rs 5,929.98 for two sales** —
and 41 site leads it was never optimising for. The old cart problem the quiz had
is now two campaigns deep on a product that does not convert. Air Light sells at
Rs 406-697 on the same account.

**The quiz has been completely frozen since 21 September.** Nine weeks, every
refresh, exactly **Rs 6,692.70 and 1,019 leads** — not one late-attributed lead.
Its three campaigns are PAUSED. `DAILY`, `REELS`, `PLACE` and `AGE` are therefore
**unchanged from the September snapshot** and were not re-pulled beyond confirming
the campaign totals still read Rs 6,692.70 / 1,019. `DAILY` is extended with
explicit zero rows to `SNAP_DAY`, which is what the invariant below requires.
The quiz is now **10.3%** of what this account spends.

## Store pixel: October is gone

`ads_get_dataset_stats` has a hard **28-day lookback**. `PIXEL` now holds the
September rows (8-29 Sep, pulled when they were in range) and **2-29 November**,
with **no October rows and no way to get them** — they were never captured while
they were reachable. The gap is real and the page shows it as a gap. Keep the
September rows; deleting them would lose the only pre-October pixel history there is.

**The timestamp offset moved.** The old rule in this file said events are stamped
**-07:00**; on this pull every bucket came back **-08:00**, because US daylight
saving ended on 1 November 2026. The rule "an IST day D is the 24 buckets from
(D-1) 12:00 through D 11:00" was written against -07:00 and is now an hour out.
**Bucket on UTC instead:** IST day D owns the UTC window
`[(D-1) 19:00, D 19:00)`, which is the same real window the old -07:00 rule
described and is immune to the next DST change. That reproduces the September
figures exactly.

A `Search` event (3 events in 28 days) appeared that is not in `EV`. It is left
out rather than reshaping every historical row for three events; add it to `EV`
if it ever gets volume.

## Every campaign is tracked (changed 25 Sep 2026)

**Count is no longer hard-coded.** The account intro used to open "Six campaigns have run on this account"; it now reads `CAMPS_ALL.length`, as does the masthead, so adding a campaign needs no prose edit. `GROUPS` gained a fourth entry, `airlight`.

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

Events are bucketed on the UTC window above, not on the stamped local hour.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
