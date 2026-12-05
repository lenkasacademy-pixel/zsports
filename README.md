# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 5 Dec 2026: delivery resumed on 1 October and the account has
quadrupled in size.** The account spending limit that stopped everything in late
September is no longer biting — `STOP_REASON` is back to `None` and the page has
cleared its own stop notice from the data. Lifetime account spend is
**₹69,728.73** across **74 days and 11 campaigns**, against ₹14,406.77 and six
campaigns at the last snapshot.

**One campaign is live:** `Air Light · Purchase (Copy)` on ₹1,500/day. It is also
the best thing on the account.

**A new product took over: the Air Light bat.** Four `Air Light · Purchase`
campaigns have spent **₹46,970.32 — two thirds of all account spend ever — for 90
purchases at ₹521.89**. That is the first line on this account that actually
sells at scale, and it needed a fourth product group (`airlight`) in `GROUPS`.

| Campaign | Status | Spend | Purchases | Each | Cart → purchase |
|---|---|---|---|---|---|
| Air Light · Purchase · Oct | PAUSED | ₹21,613.12 | 31 | ₹697.20 | 9.8% |
| **Air Light · Purchase (Copy)** | **LIVE** | ₹16,249.05 | 40 | **₹406.23** | **13.8%** |
| Air Light · Purchase (Copy 2) | PAUSED | ₹8,898.50 | 17 | ₹523.44 | 12.3% |
| Air Light · Bid cap test ₹340/₹320 | PAUSED | ₹209.65 | 2 | ₹104.83 | 15.4% |

**The live copy is the cheapest of the three real ones** — ₹406.23 a purchase
against ₹697.20 on the original — and it converts carts best. The bid cap test
spent only ₹209.65, far too little to read: two purchases at ₹104.83 is noise,
not a result.

**The quiz is finished and has not moved.** All three quiz campaigns are PAUSED
and still read exactly **₹6,692.70 and 1,019 leads** — unchanged across every
refresh since 21 September, now including two and a half months of dormancy. The
quiz-only arrays (`DAILY`, `REELS`, `PLACE`, `AGE`) are therefore untouched by
this refresh; only a `SNAP_DAY` row was appended to `DAILY` to keep the
last-row invariant. The quiz is now under a tenth of what the account does.

**The Dream Bat cart problem is confirmed, twice over.** `Dream Bat · Direct
sales` and `Dream · No AI Bat Test` have together spent **₹5,929.98 for 2
purchases** on 170 add-to-carts. The Air Light campaigns put 756 carts through
the same shop and got 90 purchases out of them. So the shop converts — it is
these two Dream campaigns that do not. Worth saying plainly before either runs
again.

**The clinic closed at ₹10,135.73 for 11 ₹199 sessions** (₹921.43 each) across
both its campaigns; the Copy took ₹837.52 and sold nothing. Both are paused.

**Meta late-attributed one more clinic purchase into September** after the last
publication, which is why the September day rows were re-pulled rather than
carried forward: the published rows had 10 clinic purchases where Meta now
reports 11. Every `DAILY_ALL` row in this refresh comes from a fresh read.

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

**The 28-day lookback now bites.** `PIXEL` holds the original September block
(8–29 Sep) plus everything the API will still serve (8 Nov – 5 Dec). The days
between, **30 Sep – 7 Nov, are gone for good** — Meta will not serve them and
they cannot be reconstructed. The funnel table therefore jumps, and the
`pixel-note` says so in the page itself, so the gap is not read as a stretch
without traffic. Keep the September rows: re-pulling cannot bring them back.

**Events are stamped in US Pacific time, and that offset moved.** The README
previously said −07:00; since US daylight time ended on 1 November the API
returns −08:00 stamps. Do not bucket on the printed offset — convert each
timestamp to an absolute instant and use the rule that an IST day D is
`[(D−1) 19:00 UTC, D 19:00 UTC)`. That is the same convention as before,
expressed so it survives the clock change.
