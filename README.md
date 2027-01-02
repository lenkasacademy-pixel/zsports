# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Snapshot 2 Jan 2027, 8:00 am IST.** `SNAP_DAY` is `2027-01-02`, the still-accruing
day, and it is the last `DAILY` row as the invariant requires. 1 January has settled
at **zero** and now sits in the totals as a full dark day.

## Status as of 2 Jan 2027: every campaign is paused and the account is dark again

**Delivery stopped after 31 December and this time nothing is hidden.** The last day
with any spend was **31 Dec, and it took only Rs 159.81** against Rs 1,183-1,821 on each
of the nine days before it — the shape of a day that stopped part-way through. 1 January
settled at Rs 0.00 and 2 January has taken nothing so far.

**The cause is different from September's.** In September the campaigns were ACTIVE and
Meta blocked them with `account_spend_limit_reached`. Now **all 11 campaigns report
PAUSED** and every one returns delivery `off` with substatus `off` — no spending-limit
substatus anywhere. Somebody switched the account off; this is a decision, not a fault.
That is also why the page prints no stop note: its detector only fires when a campaign
that is still ACTIVE and still carrying a budget serves nothing, which is a stop rather
than a pause. With nothing ACTIVE there is nothing for it to report, and that is correct
behaviour — do not hand-write a note to fill the gap.

**Worth checking with the client:** Air Light was selling at Rs 424-523 a purchase right
up to 31 December and was the only line on the account moving at volume. If the pause was
not deliberate, it is costing the best-performing campaign the account has had.

## How the account came back in October (unchanged from the previous cut)

**The account spending limit that stopped delivery on 26 September has been raised or
removed.** Delivery resumed on **9 October** and the account has run almost continuously
since. `STOP_REASON` is now `null` — set it again only if Meta reports a new substatus.
Lifetime account spend has gone from ₹14,406.77 to **₹95,908.03** across **93 delivering
days** (8 Sep – 31 Dec). Nothing has been billed on 1 January yet.

**A whole new product line appeared: Air Light.** Four campaigns
(`Air Light · Purchase · ₹1000/day` and two copies, plus a bid-cap test) have taken
**₹73,149.62 for 150 purchases, ₹487.66 each** — more than three quarters of everything
the account has ever spent, and the only line on it selling at any real volume. Best of
them is `Air Light · Purchase (Copy)`: ₹42,428.35 for 100 purchases at **₹424.28**, run
13 Nov – 31 Dec. Its `Hook5` creative alone did 54 of those at ₹388.45. The
`· ₹1000/day` original is the dear one at ₹697.20.

This changed the shape of the report: `GROUPS` now has a fourth entry, `air`, beside
quiz / clinic / dream, and the account sells **four** different things rather than three.
As ever they are never added into one cost per result.

| Group | Spend | Result | Each |
|---|---|---|---|
| Air Light | ₹73,149.62 | 150 sales | ₹487.66 |
| Z-Bat Clinic | ₹10,135.73 | 11 sessions | ₹921.43 |
| AI Bat Fit Quiz | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat | ₹5,929.98 | 2 sales | ₹2,964.99 |

**The quiz is still frozen and is now the smallest thing on the account.** Every quiz
campaign reads PAUSED and none has spent since 21 September — still exactly
**₹6,692.70 and 1,019 leads**, not one late-attributed lead has moved in three months.
`DAILY`, `REELS`, `PLACE` and `AGE` are therefore unchanged apart from `DAILY` gaining
zero rows out to `SNAP_DAY`. The page works the 102-day gap out for itself from `CAMPS`
and the day rows and says so in its own words — do not hand-write a note about it.

**Dream Bat finally made a sale** — one, on 13 October, after ₹2,981.94. A second
Dream campaign (`Dream · No AI Bat Test`) spent ₹2,948.04 for one more. Two sales on
₹5,929.98 is still the worst line on the account by a wide margin; the cart problem the
quiz funnel showed has followed it.

### The store pixel has an unrecoverable gap

`ads_get_dataset_stats` serves **only 28 days of history**. This refresh ran three months
after the last one, so **30 Sep – 3 Dec 2026 can no longer be fetched and never will be.**
`PIXEL` is therefore left covering **8–29 September**, the window the quiz was actually
live in, and the page now says so itself and explains why the rest is missing.

Do not append the fetchable December days to `PIXEL` without first teaching the funnel
about the gap: it sums every row into one "Period" line and writes a sentence off that
total, so a September + December array would report a 22-day funnel and a 28-day funnel
as one continuous period. The December store data itself is healthy — 24 Dec alone did
30 purchases with no quiz behind it — but it is about the shop, not the quiz funnel.

**To stop this recurring, the pixel needs pulling at least every 28 days.**

### Hand-written prose that had gone stale

Three sentences were hard-coded against the six-campaign account and broke:
the masthead's "6 campaigns", the account table's "All six" footer, and a note that named
`CAMPS_ALL[4]` and `CAMPS_ALL[5]` by index to explain "the two blanks in the result
column". The last one rendered as a broken half-sentence (`… Dream Bat · Direct sales
has .`) the moment Dream Bat made its first sale. All three now derive from the arrays,
which is what the rest of the page already did.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All six
campaigns on account `1811409506889048` are now first-class: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.

**Leads and purchases are never blended.** The account sells four different
things — quiz leads, ₹199 clinic sessions, Dream bats and Air Light bats — so each group
is priced in its own currency and there is deliberately no single account-wide "cost per
result". `CAMPS_ALL[i][5]` says which result kind a campaign reports, and
`CAMPS_ALL[i][2]` which group; a new group needs a matching entry in `GROUPS`.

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
| `CAMPS_ALL` | `[id, label, group, status, dailyBudget, resultKind, reach]` |
| `DAILY_ALL` | `[campIdx, date, spend, impressions, reach, clicks, lpv, atc, purchases, leads]` |
| `ADS_ALL` | `[name, campIdx, status, spend, impressions, reach, clicks, lpv, atc, purchases, leads]` |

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

**Mind the time zone when bucketing.** The events were stamped −07:00 in September but
−08:00 from 1 November, because the dataset's zone observes US daylight saving. Bucket
from **hourly** stats on a UTC window — an IST day D is the 24 hourly buckets from
`(D-1) 19:00 UTC` through `D 18:00 UTC` — rather than from a fixed −07:00 offset, or the
rows shift by an hour across the DST change. Meta's own `granularity: day` buckets are
local midnight in that zone and do **not** line up with IST days; do not use them.
