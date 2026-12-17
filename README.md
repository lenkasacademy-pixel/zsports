# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep 2026 – 17 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 17 Dec 2026: delivery resumed, and the account is now mostly a bat
shop.** The account spending limit that had it dark at the end of September is no
longer biting — `STOP_REASON` is cleared, and the live campaign spent on the
snapshot day itself. Lifetime account spend is now **₹79,427.64 across 101 days
and 11 campaigns**, up from ₹14,406.77 across 22 days and 6 campaigns.

**Five new "Air Light" purchase campaigns have taken over the account.** They sell
the Air Light bat direct and between them have spent **₹56,669.23 — 71% of
everything the account has ever spent — for 110 sales at ₹515.17 each**. One of
them, `Air Light · Purchase (Copy)`, is the only ACTIVE campaign on the account:
₹25,947.96 over 22 days for 60 sales at ₹432.47, the best cost per sale of any
bat campaign. They are grouped under a new `air` product group so they are never
blended with Dream Bat's sales, even though both sell bats.

**The quiz is finished.** All three quiz campaigns are PAUSED and have not spent
since 21 September — **87 dark days** at the snapshot. Lifetime quiz figures are
unchanged to the paisa (₹6,692.70, 1,019 leads, ₹6.57 each), so `REELS`, `PLACE`
and `AGE` are untouched. The page works the dark run out from `CAMPS` status and
the `DAILY` rows and says so in its own words — do not hand-write it.

**The cart problem the quiz had is gone on the bats.** Air Light turns adds to cart
into orders at a normal rate; Dream Bat still does not (₹5,929.98 across its two
campaigns for **2 sales**, at ₹2,965 each). `Clinic · Parel ₹199 (Copy)` spent
₹837.52 in two days in November and recorded **no sale at all** — the page names it
from the data rather than from a hand-written sentence.

**The store pixel cannot be backfilled.** `ads_get_dataset_stats` has a hard
28-day lookback, so the window 30 Sep – 18 Nov is **gone for good** and `PIXEL`
still ends in September. What the pixel can still be asked about is healthy: over
19 Nov – 16 Dec the dataset recorded **27,037 page views, 1,893 adds to cart, 805
checkouts and 163 purchases**, plus 45 clinic bookings opened and 19 slots picked.
Those totals are not on the page — `PIXEL` is a contiguous day series feeding a
"Period" total, and splicing a second, disjoint window into it would make that
total meaningless. **If the pixel funnel matters going forward, the fix is to pull
it at least every 28 days**, not to repair it afterwards.

**The 29 Sep `PIXEL` row was dropped.** It was captured as a part-day (83 page
views) and the 28-day limit means Meta can never be asked for the settled day. It
was being rendered as if it were a complete day and dragging the period total, so
`PIXEL` now ends at 28 Sep — complete days only.

**One late-attributed conversion.** Meta has since booked a purchase to the clinic
campaign on 25 Sep that was not there when September was published (8 → 9 for the
month, 11 lifetime). The day rows were corrected; this is why the whole window gets
re-pulled rather than appended to.

**Part-day drift, measured twice this refresh.** The account-level read and the
campaign-level read of 17 December, minutes apart, differed by **₹10.13**; the
campaign-level and ad-level reads differed by **₹1.27**, 16 impressions and 2 link
clicks on the same day. Both are Meta still settling, not dropped data. The
part-day row absorbs the difference so the day-rows-equal-ad-rows assertion stays
exact, and the quiz headline excludes that day entirely.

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

**The 28-day lookback is unforgiving.** Anything older than 28 days cannot be
pulled at all, at any granularity, so a gap in `PIXEL` is permanent. Also note
`aggregation: "event"` returns nothing for a long explicit window — use it for the
recent days and `aggregation: "event_total_counts"` for a 28-day total. Events were
stamped −0700 in September and −0800 from November (US daylight saving ended), so
check the offset the response reports before bucketing to IST days.
