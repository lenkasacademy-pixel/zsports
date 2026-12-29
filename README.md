# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 29 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 29 Dec 2026: delivery resumed, and the account is no longer the quiz.**
The account spending limit that stopped everything after 25 Sep has been lifted -
`STOP_REASON` is back to `None` and the page's stop note clears itself. Lifetime spend
is now **Rs 93,531.83 across 11 campaigns and 113 days**, up from Rs 14,406.77 and six
campaigns at the last snapshot.

**Air Light is the engine now.** Four Air Light purchase campaigns have taken
**Rs 70,773.42 for 148 sales at Rs 478.18** - more than seven times what the quiz ever
spent, and the only line on the account buying results at a sane price.
`Air Light - Purchase - India - Rs1000/day - Oct 2026 - Copy` is the one live campaign
(Rs 1,200/day, ACTIVE, delivery `active`): Rs 40,052.15 for 98 sales at **Rs 408.70**, its
best creative `Air Light - Hook5` at **Rs 364.70** a sale across Rs 18,968.89. The earlier
Oct campaign did 31 sales at Rs 697.20 and `Copy 2` 17 at Rs 523.44, so cost per sale has
roughly halved as the line has been iterated. The Rs 340/Rs 320 bid-cap test ran three
days for Rs 209.65 and two sales and was stopped.

**The quiz is finished, and the page says so on its own.** All three quiz campaigns are
PAUSED and have not spent since **21 September** - **99 days dark**, still exactly
Rs 6,692.70 and 1,019 leads, unmoved across every refresh since. The quiz-only arrays
(`DAILY`, `REELS`, `PLACE`, `AGE`) are therefore **unchanged in this refresh**, verified
against a fresh pull rather than assumed: the three campaigns' lifetime spend, leads and
reach all come back identical to the paisa. `DAILY` is extended with explicit zero rows
to `SNAP_DAY` so the darkness stays visible as data.

**The clinic and Dream Bat both stopped too.** Clinic - Parel Rs199 ran to 12 Oct for
Rs 9,298.21 and **11 sessions** (Rs 845.29 each), and its Copy campaign - previously "built
and never switched on" - did finally run, on 2-3 Nov, taking **Rs 837.52 for no session at
all**. Dream Bat Direct Sales closed at Rs 2,981.94 for **one** sale, and the
`Dream - No AI Bat Test` follow-up at Rs 2,948.04 for **one** more. Between them the two
Dream lines spent **Rs 5,929.98 for 2 sales** against 41 site leads and 170 adds to cart -
the cart problem the last snapshot flagged on Dream Bat is now confirmed across both.

**Air Light is a fourth product line, so it gets its own group.** `GROUPS` gained an
`airlight` entry (sells "Air Light bats, direct", unit "sale"). Folding it into Dream Bat
would have put Rs 70,773 of a different product under the wrong name. `CAMPS_ALL` keeps
indexes 0-5 exactly as published and appends 6-10, so no historical `DAILY_ALL` or
`ADS_ALL` row re-labels itself.

**Four hard-coded strings had to be derived.** The page's claim that every sentence comes
from the arrays was not quite true: `"Six campaigns have run on this account"`,
`" - 6 campaigns - "` in the masthead, `"All six"` in the table footer, and the
`acct-note` sentence naming `CAMPS_ALL[4]` and `CAMPS_ALL[5]` by index were all literals.
With 11 campaigns the first three read wrong, and the fourth asserted that the Clinic Copy
campaign "was built and never switched on" (it has since spent) and that Dream Bat had
"not one sale yet" (it has one) - which collapsed its sentence to
`"Dream Bat - Direct sales has ."`. All four now compute from `CAMPS_ALL`/`GROUPS`.

**The store pixel is the one thing this refresh cannot bring forward.**
`ads_get_dataset_stats` allows a **28-day lookback**, so the October and November buckets
are permanently out of reach and the series cannot be made continuous. `PIXEL` is
therefore left exactly as published, ending 29 Sep, and the quiz funnel it feeds is
labelled as the quiz-era funnel. **If the client wants a continuous site funnel, the
pixel has to be pulled on a schedule** - a backfill is not possible after 28 days.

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
