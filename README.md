# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 2 Dec 2026: the spending-limit stop is over, the account spent
another ₹52,545 — and now everything on it is paused.** The account spending limit
that had frozen delivery since 26 September was raised or removed; `STOP_REASON` is
back to `None`. Lifetime spend has gone from ₹14,406.77 to **₹66,952.11** across
86 days (8 Sep – 2 Dec).

**Five new campaigns opened, and they are a different business from the quiz.** All
five sell a bat called **Air Light** (four campaigns) or re-test Dream Bat (one), all
optimising for Purchase:

| campaign | ran | spend | purchases | each |
|---|---|---|---|---|
| Air Light · Purchase · Oct | 14 Oct – 13 Nov | ₹21,613.12 | 31 | ₹697.20 |
| Air Light · Purchase (Copy) | 13 Nov – 2 Dec | ₹13,472.43 | 32 | **₹421.01** |
| Air Light · Purchase (Copy 2) | 21–26 Nov | ₹8,898.50 | 17 | ₹523.44 |
| Dream · No AI Bat Test | 28 Oct – 14 Nov | ₹2,948.04 | 1 | ₹2,948.04 |
| Air Light · Bid Cap Test ₹340/₹320 | 20–22 Nov | ₹209.65 | 2 | ₹104.83 |

That meant a **fourth group** in `GROUPS` (`air`, "Air Light bats, direct"). The four
groups are now priced separately, as the no-blending rule requires: quiz ₹6.57 a lead,
Air Light **₹538.95 a sale** (82 sales on ₹44,193.70), Z-Bat Clinic ₹921.43 a session
(11 on ₹10,135.73), Dream Bat ₹2,964.99 a sale (2 on ₹5,929.98).

**The same creative got much cheaper when it was duplicated.** `Air Light - Hook1` is
the account's workhorse and appears in three campaigns: ₹696.49 a purchase in the
original October campaign (₹17,412.18 / 25), **₹368.59 in the Copy** (₹11,426.21 / 31)
and ₹520.82 in Copy 2 (₹7,291.51 / 14). Same hook, three prices — worth understanding
before the next round.

**Dream Bat finally sold something.** The cart problem flagged in the last refresh has
broken: `Dream · Value · front` recorded the campaign's first purchase, and the
separate `Dream · No AI Bat Test` added a second. Two sales on ₹5,929.98 is still
₹2,964.99 each — by far the dearest line on the account — but it is no longer zero.

**Everything reads PAUSED at Meta.** The last day with any delivery was 1 December
(₹471.87); nothing has served on the 2nd. Because no campaign is ACTIVE, the page's
stop-detection block renders nothing — that is correct and deliberate: a fully paused
account is a decision, not a delivery fault, and the page only raises the alarm when a
campaign is ACTIVE, carries a budget and still serves zero.

**The quiz has not moved at all.** Nine refreshes now at exactly ₹6,692.70 and 1,019
leads, with all three campaigns PAUSED and **72 days dark** since 21 September. Every
quiz-only array (`DAILY`, `REELS`, `PLACE`, `AGE`, `PIXEL`, `CAMPS`) is therefore
unchanged apart from `DAILY`, which is extended with zero rows so its last row is
`SNAP_DAY` as the invariant requires. The page works the dark run out for itself.

### The store pixel is alive, but its history cannot be back-filled

`ads_get_dataset_stats` retains **only 28 days** — a start_time older than that is
rejected outright. So the pixel history for **30 Sep – 4 Nov is gone for good** and
`PIXEL` is left as the September series, which is the quiz's own funnel window and the
section it sits in is quiz-only. Do not splice a November block onto it: the gap would
draw as a flat line, and November store traffic has nothing to do with a quiz that
stopped on 21 September.

The pixel itself is busy. Over 5 Nov – 1 Dec it recorded roughly 700–2,250 PageViews a
day, AddToCart on every day, and **216 raw Purchase events** (peak 24 on 17 Nov),
against the 95 purchases Meta attributes to ads over the whole 86 days. As before, the
pixel counts all site traffic, not only visitors from ads. `ClinicBookOpened`,
`ClinicSlotPicked` and `Schedule` are all still firing.

Note: a `ads_get_dataset_stats` call with no explicit `start_time` returned an empty
`stats` array; the same window asked for explicitly returned full data. **Do not read
an empty default-window response as "the pixel is dead"** — pass the window explicitly
before concluding anything.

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

- **Hand-written counts go stale.** Three sentences were hard-coded and wrong the
  moment a campaign was added: the masthead said "6 campaigns", the account table
  footer said "All six", and the result-column note named campaigns 4 and 5 by index
  — so when Dream Bat recorded its first sale the sentence rendered as
  "Dream Bat · Direct sales has ." on the live page. All three now compute from
  `CAMPS_ALL`/`DAILY_ALL`. Keep it that way: if you find yourself typing a number
  into prose, derive it instead.
- **Append new campaigns to the end of `CAMPS_ALL`** so no historical `DAILY_ALL` or
  `ADS_ALL` row re-labels itself; indexes 0–5 are the original six.
- **A new result kind needs a new `GROUPS` entry**, not a merge into an existing one.
  The Air Light campaigns sell a different bat from Dream Bat and are priced apart.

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
