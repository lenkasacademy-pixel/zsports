# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat - every Meta campaign | from 8 Sep 2026, rolling (now to 18 Dec) | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 18 Dec 2026: the account is running again, and it is selling bats.**
The spending limit that had the account dark at the end of September was lifted;
delivery resumed on **1 Oct** and has run, with gaps, ever since. `STOP_REASON` is
back to `None` and the page has cleared its own stop note.

**The account pivoted.** What it now spends money on is a direct-sale bat called
**Air Light**, on four campaigns that did not exist at the last snapshot:

| Campaign | Spend | Purchases | Each | Status |
|---|---|---|---|---|
| Air Light - Purchase (Copy) | Rs 27,746.70 | 63 | Rs 440.42 | **live** |
| Air Light - Purchase - Oct | Rs 21,613.12 | 31 | Rs 697.20 | paused |
| Air Light - Purchase (Copy 2) | Rs 8,898.50 | 17 | Rs 523.44 | paused |
| Air Light - Bid cap test Rs 340/Rs 320 | Rs 209.65 | 2 | Rs 104.83 | paused |

Air Light is **Rs 58,467.97 for 113 sales, Rs 517.42 each** - 72% of everything the
account has ever spent, and it needed a fourth group (`airlight`) in `GROUPS` so its
spend is not filed under Dream Bat. `Air Light - Hook1` is the workhorse across every
one of them; in the live campaign it is at **Rs 395.24 a sale** against Hook3's
Rs 2,046.22.

**Cost per sale is falling as the copies iterate**: Rs 697.20 (Oct) to Rs 523.44
(Copy 2) to Rs 440.42 (Copy, live). The Rs 209.65 bid-cap test is too small to read -
2 sales - but it is the cheapest line on the board and worth a real budget.

**Dream Bat finally sold.** It closed at Rs 2,981.94 for **1 purchase** on 13 Oct -
the cart problem flagged at the last snapshot was real but not total. Its successor
`Dream - No AI Bat test` took Rs 2,948.04 for 1 more. Together the Dream group is
Rs 5,929.98 for 2 sales, **Rs 2,964.99 each** - six times what Air Light pays.

**The clinic stopped.** `Clinic - Parel Rs 199 sessions` ran to 12 Oct and closed at
Rs 9,298.21 for 11 sessions (Rs 845.29 each, against a Rs 199 ticket). Meta
late-attributed a **ninth September purchase** to 25 Sep after publication, which is
why its September figure moved. Nine new `Clinic Rs 199 - Reel ...` creatives ran in
October and none beat `Video 4 - Copy 3 Local offer`. `Clinic - Parel Rs 199 (Copy)`
spent Rs 837.52 across 2-3 Nov and sold nothing.

**The quiz never came back.** All three quiz campaigns are still PAUSED, still at
exactly **Rs 6,692.70 and 1,019 leads**, unmoved since 21 September - now 88 days
dark. `DAILY`, `REELS`, `PLACE`, `AGE` and `PIXEL` are unchanged from the last
snapshot because the underlying numbers are unchanged, not because they were skipped.

> **But the quiz is still producing leads for free.** The store pixel over the last
> 28 days (20 Nov - 17 Dec) records **409 `BatFitStarted` and 154 `Lead` events, a
> 37.7% completion rate, on zero quiz ad spend.** The quiz page is still on the site
> and people are still finding it. At the Rs 6.57 a lead the quiz used to pay, 154
> leads is about Rs 1,000 of value a month that nobody is paying for. Worth telling
> the client before deciding the quiz is finished.

The same 28 days of store pixel: 28,010 PageView, 15,546 ViewContent, 1,954 AddToCart,
827 InitiateCheckout, **179 Purchase**, 45 ClinicBookOpened. The shop is busy.

## The store pixel cannot be back-filled

`ads_get_dataset_stats` has a **hard 28-day lookback**. `PIXEL` holds 8-29 Sep, and
1 Oct - 19 Nov can no longer be fetched from Meta by any call this report can make.
That window is gone unless it was captured at the time.

`PIXEL` was therefore **left at its September window on purpose**. It drives the quiz
funnel table - page views to quiz starts to leads to cart to orders - and appending
the last 28 days would mix 28,010 page views of Air Light bat traffic into a funnel
whose denominator is supposed to be quiz traffic. The period start rate would collapse
from a real number to a meaningless one. If the store pixel deserves to be on the page,
it needs its own section, not these rows.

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

### Two rendering rules the long window forced

- **`DAILY` still runs to `SNAP_DAY`** - the invariant is intact - but the quiz has
  been dark since 21 Sep, so ~88 of its rows are zeros. The day-by-day bars and table
  now **fold a run of consecutive dead days into one row** ("22 Sep - 17 Dec - 87 dark
  days"). This is rendering only: `DAILY` keeps every row, `SNAP_DAY` always keeps its
  own row, and no total changes.
- **The campaign count is read from `CAMPS_ALL.length`**, not written out. The masthead,
  the account intro and the table's total row said "six" / "All six"; there are eleven
  campaigns now. Likewise the note explaining the blanks in the result column is derived
  from which campaigns have spend and which have results - it named campaigns 4 and 5 by
  hand and both had moved on.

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
