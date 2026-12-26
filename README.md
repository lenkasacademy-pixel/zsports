# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 26 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 26 Dec 2026: delivery has resumed, the account spending limit is
no longer biting, and the account has pivoted off the quiz onto bat sales.**
`STOP_REASON` is back to `None`. One campaign,
**Air Light · Purchase · India · ₹1000/day · Oct 2026 – Copy**, is ACTIVE and
delivering on ₹1,200/day; it served on the snapshot day itself.

**The quiz, which this report is named after, has not spent since 21 September.**
Ninety-six days dark. All three quiz campaigns are PAUSED and their figures are
*byte-identical* to the last eight refreshes — ₹6,692.70 and 1,019 leads, not one
late-attributed lead. The quiz-only arrays (`DAILY` spend/leads, `REELS`, `PLACE`,
`AGE`) are unchanged by this refresh; only `DAILY`'s trailing zero rows were
extended so the last row is `SNAP_DAY`.

**What the account did instead.** Since the last snapshot it has spent
**₹89,123.28 across 110 days** against ₹14,406.77 before — six times over — and
**five new campaigns** appeared, four of them selling the *Air Light* bat:

| Campaign | Spend | Purchases | Per purchase |
|---|---|---|---|
| Air Light · Purchase (Copy) — **ACTIVE** | ₹35,643.60 | 84 | ₹424.33 |
| Air Light · Purchase · India | ₹21,613.12 | 31 | ₹697.20 |
| Air Light · Purchase (Copy 2) | ₹8,898.50 | 17 | ₹523.44 |
| Air Light · Bid Cap Test ₹340/₹320 | ₹209.65 | 2 | ₹104.83 |
| Dream · No AI Bat Test | ₹2,948.04 | 1 | ₹2,948.04 |

That is a fourth product group, `airlight`, added to `GROUPS`. The account now
sells **four** different things, so the no-blended-cost-per-result rule matters
more than ever.

**The Dream Bat cart problem resolved itself, barely.** Dream Bat · Direct sales
finally recorded **1 purchase** on ₹2,981.94 (it had 0 on ₹1,337.01 at the last
snapshot). One sale on three thousand rupees is still a cart problem, not a fix.

**The clinic came back and then stopped.** Z-Bat Clinic · Parel ran again on five
October days, closing at ₹9,298.21 for **11 purchases**; Meta also attributed a
purchase back to 25 September after that day was published. Its Copy ran for the
first time on 2–3 November, took ₹837.52 and recorded nothing.

**Hand-written prose removed.** Three sentences on this page were written by hand
and had gone stale: the account intro said *"Six campaigns have run"* (it is now
11), and the reach note named campaign indexes 4 and 5 to say one *"was built and
never switched on"* (it has since run) and the other had *"not one sale yet"* (it
has one). All three now derive from the arrays. If you add a campaign, nothing
needs rewording.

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
- Each campaign's `DAILY_ALL` rows equal its `ADS_ALL` rows on spend, impressions,
  page views, adds to cart, purchases and leads. **Expect a rupee or two of drift
  between a campaign-level pull and an ad-level pull taken minutes apart while a
  campaign is live** — on this refresh the one ACTIVE campaign read ₹35,641.97 at
  campaign level and ₹35,643.60 at ad and day level, ₹1.63 apart, because 26 Dec
  was still accruing between the two calls. Day rows and ad rows agreeing with
  *each other* is the check that matters; the page derives campaign spend from
  `DAILY_ALL`.
- `AGE` totals equal `DAILY` totals on spend and leads.
- `PLACE` matches `DAILY` exactly on leads; a few rupees of spend drift is
  Meta's own breakdown rounding and is reported on the page (`PLACE_DRIFT`).

### Store pixel — and why the series has a permanent hole

Pull with `ads_get_dataset_stats`, `aggregation: "event"`, `granularity: "hour"`,
unix `start_time`/`end_time`; **max lookback 28 days**. These counts cover all site
traffic, not only visitors from ads, so they run ahead of the Meta lead count — the
page says so.

**The timezone offset is not fixed.** The dataset is stamped in US Pacific time,
which was **−07:00** in September and is **−08:00** from 1 November. Bucketing on
the *local clock* would silently shift every day boundary by an hour across the
daylight-saving change. **Bucket on UTC instead:** IST day D is the 24 hourly
buckets from **(D−1) 19:00 UTC through D 18:00 UTC**, which is exactly the same
window the old “(D−1) 12:00 through D 11:00 at −07:00” rule described, and is
offset-independent. Verified: the 28 rebuilt days sum to the dataset's own
unbucketed event totals exactly.

**The 28-day limit is permanent, not a retry problem.** This refresh ran 88 days
after the last one, so **30 Sep – 28 Nov can never be pulled** — the API will not
look back that far, now or ever. `PIXEL` therefore carries 8–29 Sep and
29 Nov–26 Dec with a gap between, and the page detects the gap from the array
itself and says the funnel totals cover only the days present. Do not fill the
hole with zeros: zeros would read as "no traffic", which is false.

`PIXEL_PARTIAL` lists days captured mid-day that can no longer be refilled —
currently `2026-09-29`, which was `SNAP_DAY` at the previous snapshot. The funnel
table marks those rows the same way it marks the live day, so a stale part-day is
never read as a full one.

`Search` fires on this dataset (3 events in the window) but is **not** in `EV` and
is deliberately not carried; adding it would change every `PIXEL` row's width.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
