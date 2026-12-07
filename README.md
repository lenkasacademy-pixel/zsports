# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 7 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 7 Dec 2026: the account is running again, and it is selling bats.**
The account spending limit that stopped delivery on 26 Sep has been raised or removed —
the activity log shows no entry for it, but delivery resumed on 1 Oct and has run since.
`STOP_REASON` is back to `None`; set it again only when Meta gives a reason on a live
campaign. Lifetime account spend is now **₹73,682.45** across 8 Sep – 7 Dec.

**The money has moved to a product the quiz never touched.** Four new *Air Light ·
Purchase* campaigns have taken **₹50,924.04 for 100 purchases, ₹509.24 each** — more than
two thirds of everything the account has ever spent, and the only line on the account
that converts at scale. One of them, *Air Light · Purchase (Copy)*, is the single
campaign still live, on ₹1,500/day. A ₹340/₹320 bid-cap test ran for three days in
November on ₹209.65 and bought 2 purchases; too small to read.

| Group | spend | result | each |
|---|---|---|---|
| Air Light (4 campaigns) | ₹50,924.04 | 100 purchases | **₹509.24** |
| Z-Bat Clinic (2) | ₹10,135.73 | 11 ₹199 sessions | ₹921.43 |
| AI Bat Fit Quiz (3) | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat (2) | ₹5,929.98 | 2 sales | ₹2,964.99 |

`GROUPS` gained a fourth entry, **`airlight`**, because the account now sells four
different things. Keep them apart: a quiz lead, a ₹199 clinic session, a Dream bat and
an Air Light bat are not interchangeable and there is still deliberately no account-wide
"cost per result".

**The quiz is still frozen, nine refreshes running.** All three quiz campaigns read
PAUSED and none has spent since 21 September — still exactly ₹6,692.70 and 1,019 leads,
with not even a late-attributed lead moving. It has now been dark for **77 days**. The
quiz-only arrays (`DAILY`, `REELS`, `PLACE`, `AGE`, `H`) are therefore unchanged; only
`DAILY` grew, with explicit zero rows carried forward so its last row is `SNAP_DAY`.
They also read PAUSED on 20 and 21 September while spending, so do not assume a PAUSED
status means a campaign is finished — always re-pull the days, and the days either side
of the last snapshot too.

**Dream Bat has now had two tries and two sales.** *Dream Bat · Direct sales*
(₹2,981.94, 1 purchase) and *Dream · No AI Bat test* (₹2,948.04, 1 purchase) have between
them taken 170 adds to cart and 41 site leads for those two sales. The cart problem
first flagged on the quiz funnel is still there on a campaign that does not touch the
quiz — worth deciding about before a third try.

**One campaign has spent with nothing to show for it:** *Clinic · Parel ₹199 (Copy)*,
₹837.52 over two days in November, no sessions. The page works that out from the data and
names it itself; do not hand-write that note.

**Meta revised one September day after publication**: 25 Sep gained a clinic purchase
(0 → 1). Nothing else in September moved — every other day reconciles to the paisa.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All eleven
campaigns that have ever spent on account `1811409506889048` are first-class: `CAMPS_ALL`,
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
| `ALL_DAYS` | every day from the first to `SNAP_DAY`; the account section walks it |
| `CAMPS_ALL` | `[id, short name, group, status, daily budget, result kind, reach]` — **append only** |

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

**`PIXEL` is pinned to 8-29 Sep and cannot be extended backwards.** The 28-day
lookback is a hard limit: on the 7 Dec refresh Meta would serve only 9 Nov onward, so
30 Sep – 8 Nov is gone for good and can never be filled in. Those rows are the quiz's
own run, which is what this section is about, so they are left where they are rather
than spliced to a December window that would mix the quiz funnel with Air Light
traffic and make the "page views → quiz starts" line meaningless. The page says the
window it is showing, read off the array. If the client ever wants current store-side
numbers, pull them as a separate section rather than appending to `PIXEL`.
