# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 14 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 14 Dec 2026: the spending limit was lifted, the account ran hard
for ten weeks on a brand-new product, and now every campaign on it is paused.**
Delivery resumed on **1 Oct 2026** — the account spending limit that stopped it on
26 Sep is no longer binding — and ran until **9 Dec**. Since the 10th nothing has
served, but this time it is not a limit: **all 11 campaigns read PAUSED at Meta**, so
the page's delivery-stop note stays silent on purpose. `STOP_REASON` is back to
`None`. Lifetime account spend is now **Rs 77,605.98**, up from Rs 14,406.77.

**The account has a new product line, and it is now most of the account.**
Five campaigns appeared after the last snapshot, four of them for an **Air Light**
bat:

| Campaign | Spend | Purchases | Each |
|---|---|---|---|
| Air Light · Purchase (Copy) | Rs 24,126.30 | 53 | Rs 455.21 |
| Air Light · Purchase · Oct | Rs 21,613.12 | 31 | Rs 697.20 |
| Air Light · Purchase (Copy 2) | Rs 8,898.50 | 17 | Rs 523.44 |
| Air Light · Bid Cap Test | Rs 209.65 | 2 | Rs 104.83 |
| **Air Light total** | **Rs 54,847.57** | **103** | **Rs 532.50** |

Air Light is **71% of everything this account has ever spent** and the only line on
it selling at any real volume. `CAMPS_ALL` carries it as a fourth group kind,
`airlight`, so the account section prices it in its own currency alongside quiz
leads, Rs 199 clinic sessions and Dream Bat sales — the page now says "4 different
things" on its own.

**The quiz has not moved at all — thirteen refreshes now.** Still exactly
**Rs 6,692.70 and 1,019 leads**, to the paisa, with not even a late-attributed lead
shifting. All three quiz campaigns remain PAUSED and none has spent since
21 September. `DAILY`, `REELS`, `PLACE` and `AGE` are therefore unchanged apart from
`DAILY` being padded with zero rows out to `SNAP_DAY`, which keeps the invariant that
the last row is the snapshot day. When the quiz is dark this report describes a
smaller and smaller share of what the account does — it is now 8.6% of lifetime
spend. Worth saying to the client rather than letting the page look idle.

**Dream Bat finally sold something.** The original Dream Bat campaign is at
Rs 2,981.94 with **1 purchase** (it had none and 14 site leads at the last snapshot),
and a second test, `Dream · No AI Bat Test`, took Rs 2,948.04 for **1 purchase** and
17 site leads. Two sales on Rs 5,929.98 is **Rs 2,964.99 a sale** — still the cart
problem the quiz funnel had, now on two campaigns that never touch the quiz, and
still the thing to flag before it spends more.

**The clinic restarted on new creative.** It is at Rs 9,298.21 and **11 purchases**
(Rs 845.29 each), up from Rs 6,377.06 and 8. The `Video 4 · Copy 3 Local offer` ad that
carried it in September has been joined by **nine new `Reel` creatives**, which took
Rs 2,559.07 between them for 2 purchases. Its copy campaign also ran for the first
time (Rs 837.52, no purchase).

**Meta revised 25 September after publication:** the clinic gained a purchase on that
day that was not there before (its day rows now sum to 11, matching the campaign
total). Nothing else in September moved. This is exactly what the campaign-vs-day
reconciliation is there to catch — re-pull the old days, do not append.

**The store pixel history is gone and cannot be recovered.** `ads_get_dataset_stats`
has a hard **28-day lookback**, so the site-event history for 30 Sep – mid-Nov can no
longer be read through the API. `PIXEL` is therefore **left exactly as it was**,
covering 8-29 Sep. That is the right window anyway: the quiz funnel section exists to
explain the quiz's own delivery, and the quiz only ever ran in September. Extending
`PIXEL` into the Air Light period would put a 47-day hole in the middle of the table
and silently blend two disjoint windows into one "Period" total. **Do not do it.** If
the client ever needs the Oct-Nov site history, it has to come from the shop's own
analytics, not from Meta.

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
`start_time`/`end_time`; max lookback 28 days. Events are stamped **−07:00**, and
an IST day D is the 24 buckets from (D−1) 12:00 through D 11:00. These counts
cover all site traffic, not only visitors from ads, so they run ahead of the Meta
lead count — the page says so.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.

**The 28-day lookback is a hard wall and a gap in `PIXEL` is permanent once it
opens.** `PIXEL` stops at 29 Sep 2026 and is deliberately not extended — the site
history for 30 Sep onward aged out before this refresh. See the status section at
the top.
