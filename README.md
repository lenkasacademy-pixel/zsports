# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 19 Dec 2026: delivery resumed and the account has pivoted to
Air Light.** The account spending limit that stopped everything in late September
has been raised or removed - delivery restarted on 1 October and the account has
since spent its way to **Rs 82,202.33** lifetime, from Rs 14,406.77 at the last
published snapshot. `STOP_REASON` is now `null`.

**The quiz is over.** All three quiz campaigns remain PAUSED and have still not
spent a rupee since 21 September - frozen at exactly **Rs 6,692.70 and 1,019
leads** across every refresh since. The quiz-only sections (`DAILY`, `REELS`,
`PLACE`, `AGE`, `PIXEL`) are unchanged apart from the zero rows that carry `DAILY`
forward to `SNAP_DAY`. The quiz is now 8% of what the account has spent.

**What the account actually sells now is the Air Light bat.** Five campaigns ran
in October-December:

| Campaign | Spend | Purchases | Each |
|---|---|---|---|
| `Air Light - Purchase - Copy` (LIVE) | Rs 28,722.65 | 63 | Rs 455.92 |
| `Air Light - Purchase - Oct` | Rs 21,613.12 | 31 | Rs 697.20 |
| `Air Light - Purchase - Copy 2` | Rs 8,898.50 | 17 | Rs 523.44 |
| `Dream - No AI Bat Test` | Rs 2,948.04 | 1 | Rs 2,948.04 |
| `Air Light - Bid Cap Test Rs340/Rs320` | Rs 209.65 | 2 | Rs 104.83 |

`Air Light - Purchase - Copy` is the only campaign still live and is the cheapest
line on the account at **Rs 455.92 a purchase**, improving on the original
Rs 697.20. The three-day bid-cap test is too small to read. **Dream Bat's cart
problem persists**: across both Dream campaigns, Rs 5,929.98 has produced 170 adds
to cart and 41 site leads for **2 sales**.

**Campaign statuses go stale.** `Clinic - Parel Rs199 sessions` and
`Dream Bat - Direct sales` were carried as ACTIVE from the September snapshot and
are both PAUSED now. Re-read `status`, `daily_budget` and Meta's de-duplicated
`reach` for every campaign on every refresh, not just the new ones - a wrong
status feeds the page's own delivery-stop detection.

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

### Checks that must pass before publishing

- `REELS` totals equal `DAILY` totals on spend, impressions **and** leads.
- `AGE` totals equal `DAILY` totals on spend and leads.
- `PLACE` matches `DAILY` exactly on leads; a few rupees of spend drift is
  Meta's own breakdown rounding and is reported on the page (`PLACE_DRIFT`).

### Store pixel

Pull with `ads_get_dataset_stats`, `aggregation: "event"`, unix
`start_time`/`end_time`; max lookback 28 days. These counts cover all site
traffic, not only visitors from ads, so they run ahead of the Meta lead count -
the page says so.

**Group by the absolute UTC instant, not by the printed local hour.** Events were
stamped **-07:00** when this report was first built, and the rule written down then
was "an IST day D is the 24 buckets from (D-1) 12:00 through D 11:00". That rule
silently breaks after the US daylight-saving change on 1 November 2026: events are
now stamped **-08:00**, and the same wall-clock window would be shifted an hour.
The DST-proof form of the identical rule is

    IST day of a bucket = (bucket time in UTC + 5 hours), date part

which puts an IST day at the buckets from (D-1) 19:00 UTC through D 18:00 UTC -
exactly what the old rule produced under -07:00. Use this.

**There is a permanent hole in `PIXEL` from 30 Sep to 21 Nov 2026.** The lookback
is 28 days and no snapshot was taken in between, so those days cannot be recovered
from the API by any query. `PIXEL` therefore runs 8-29 Sep and then 22 Nov-19 Dec.
Do not try to fill the gap; do not let a future refresh quietly drop the September
rows either, because they are the only copy that exists.

A `Search` event now fires on the store and is **not** in `EV`. It is left out
rather than appended, because adding a column changes the row shape of every
historical `PIXEL` row. Add it only as part of a deliberate `EV` change.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
