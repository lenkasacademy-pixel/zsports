# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 10 Dec 2026: delivery came back in October, and the account has
become an Air Light bat-sales account.** The spending limit that stopped it in
late September is gone — Meta has billed every day since, and ₹10,000 was added
to the balance on 30 Nov and again on 7 Dec. Lifetime spend is now
**₹77,604.26** across 8 Sep – 10 Dec, up from ₹14,406.77 at the last cut.
`STOP_REASON` is back to `None`.

**Nothing is running right now, and that is deliberate.** Every one of the 11
campaigns reads PAUSED. The last live one, `Air Light · Purchase · India ·
₹1000/day · Oct 2026 – Copy` (`120253876814030067`), was switched off by Abhijeet
Lenka at **9 Dec, 10:16 pm IST** (activity log, Power Editor) after spending
₹1,198.21 that day. So 10 Dec is a zero day by choice, not a delivery failure —
and the page's stop note correctly stays silent, because it only fires when a
campaign is still ACTIVE and serving nothing. That campaign has been flipped on
and off repeatedly (off 1 Dec, on 4 Dec, off 8 Dec, on 9 Dec 10:40 am, off
9 Dec 10:16 pm), so expect its day rows to be gappy.

**Five new campaigns since the last snapshot**, all appended to the end of
`CAMPS_ALL` so no historical row re-labels itself:

| # | Campaign | Spend | Sales | Each | Ran |
|---|---|---|---|---|---|
| 6 | `Air Light · Purchase · Oct` | ₹21,613.12 | 31 | ₹697.20 | 27 days, 14 Oct – 13 Nov |
| 7 | `Dream · No AI Bat test` | ₹2,948.04 | 1 | ₹2,948.04 | 6 days, 28 Oct – 12 Nov |
| 8 | `Air Light · Purchase · Oct (Copy)` | ₹24,124.58 | 53 | **₹455.18** | 19 days, 13 Nov – 9 Dec |
| 9 | `Air Light · Bid cap test ₹340/₹320` | ₹209.65 | 2 | ₹104.83 | 3 days, 20–22 Nov |
| 10 | `Air Light · Purchase · Oct (Copy 2)` | ₹8,898.50 | 17 | ₹523.44 | 6 days, 21–26 Nov |

**Air Light is now 71% of everything the account has ever spent** —
₹54,845.85 for **103 purchases at ₹532.48 each**, 875 adds to cart and an
11.8% cart-to-sale rate. It is the first thing on this account that converts at
volume. `Air Light - Hook1` carries it: ₹41,126.96 across the four campaigns for
**81 of the 103 sales, ₹507.74 each**. Hook3 (₹638.93), Hook5 (₹566.79) and
Hook4 (₹688.74) all cost more per sale on a tenth of the spend; **Hook2 has 1,013
impressions, 19 page views and no sales at all** and is worth retiring.
The ₹340/₹320 bid-cap test is too small to read: 3 days, ₹209.65, 2 sales.

**A fourth product group was added to the page: `air` / "Air Light".** `GROUPS`
had quiz / clinic / dream; Air Light is a different bat model from Dream, and
folding it into `dream` would have hidden the account's largest line. Both sell
bats, so their *results* are the same kind — the groups stay separate because
they are separate offers, not because the numbers are incomparable.

**The clinic restarted and finished at ₹921.43 a session.** `Clinic · Parel
₹199 sessions` ran 9 more days into October, closing at ₹9,298.21 for **11
sessions** (₹845.29 each) against ₹6,377.06 / 8 at the last cut. Nine new
`Reel * Hook * v2` creatives appeared under it; the old `Video 4 · Copy 3 Local
offer` still did ₹6,739.14 of the ₹9,298.21 and 9 of the 11 sessions. The Copy
campaign finally spent too — ₹837.52 over 2–3 Nov — and booked **nothing**.
Together the clinic group is ₹10,135.73 for 11 sessions, ₹921.43 each. At a
₹199 ticket that is not a business; it is a lead-generation cost.

**Dream Bat is still the cart problem.** Across both Dream campaigns:
₹5,929.98, 888 landing page views, **170 adds to cart and 2 sales**. The
`No AI Bat test` spent ₹2,948.04 for 98 adds to cart and **one** purchase. Same
shape as the quiz funnel's old cart problem, now on its third campaign. Worth
settling before more budget goes in.

**The AI Bat Fit Quiz has not moved at all.** Still exactly ₹6,692.70 and 1,019
leads — the tenth refresh at the same figures, not one late-attributed lead. Its
last spending day was **21 September**, so it is now **80 days dark**, and all
three quiz campaigns read PAUSED. `REELS`, `PLACE`, `AGE` and `PIXEL` were
re-pulled and come back **byte-identical** to the last snapshot.

**Worth knowing:** the quiz's own breakdowns, placement and age tables, and the
store-pixel funnel are all September data now, while the account tables above
them run to 10 December. The page says so for the pixel funnel; see the Store
pixel note below for why that one can never be back-filled.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every
campaign on account `1811409506889048` is first-class: `CAMPS_ALL`, `DAILY_ALL`
(a row per campaign per day) and `ADS_ALL` (a row per ad) drive the account
section at the top, and every campaign gets its own creative table. That is
**11 campaigns** as of 10 Dec 2026, up from six. The count in the page's opening
line is computed from `CAMPS_ALL.length` — it used to be the hard-coded word
"Six", which is why it had to change here; don't hard-code it again.

One campaign is deliberately left out: `OLD · DO NOT USE · Z-Bat Clinic Leads`
(`120252806446910067`) is ARCHIVED with ₹0 spend and no impressions. Add it the
day it spends, appended to the end.

**Leads and purchases are never blended.** The account sells four different
things — quiz leads, ₹199 clinic sessions, Dream bats and Air Light bats — so each
group is priced in its own currency and there is deliberately no single
account-wide "cost per result". `CAMPS_ALL[i][5]` says which result kind a
campaign reports, and `CAMPS_ALL[i][2]` which group it belongs to
(`quiz` / `clinic` / `dream` / `air`).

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
| `DAILY` | `[date, spend, impressions, lpv, cart adds, leads]`, one per day, contiguous |
| `REELS` | `[creative, spend, impressions, lpv, cart adds, leads, [campaign indexes]]`, sorted by spend desc |
| `PLACE` | `[platform, position, spend, impressions, lpv, leads]` |
| `AGE` | `[band, gender, spend, impressions, lpv, leads]` |
| `PIXEL` | `[date, ...counts in EV order]` — `EV` names the events |
| `SNAP_DAY` | the still-running day; `SNAP_TS` the snapshot stamp |

**The last `DAILY` row must be `SNAP_DAY`.** The page treats that day as still
accruing: it is shown separately, labelled "so far", and excluded from every
headline total and from the blended cost per lead. That is the guard against
Meta's ~48h revisions — a part-day must never set a headline number.

**`DAILY` is contiguous, including dark days**, and `darkDays` on the page is
literally a count of `DAILY` rows after the last spending one — so skipping empty
days would make the page understate how long the quiz has been off. On the
10 Dec 2026 refresh that means **94 rows, 72 of them all-zero**, because the quiz
stopped on 21 September while the account carried on. The page reports it
correctly ("dark for 80 days", "every quiz campaign is now paused"), but a
72-row empty table is poor reading for a client. **If the quiz stays dark, the
quiz-only sections want their own window rather than the account's** — that is a
code change, not a data refresh, and it needs a decision rather than a quiet fix.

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

**`PIXEL` can never be back-filled, so it is frozen at 8–29 Sep 2026.** The 28-day
lookback is hard: by 10 Dec 2026 the quiz's own window was out of reach, and the
only days still retrievable (mid-Nov onward) are days the quiz did not run. Rather
than splice two disjoint windows into one table and one meaningless "Period" row,
`PIXEL` is left exactly as captured and the page now names the window it covers,
computed from `PIXEL`'s own first and last rows. **Pull the store pixel on every
refresh while the window is still inside 28 days** — a skipped refresh loses those
days permanently.
