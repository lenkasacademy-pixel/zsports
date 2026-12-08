# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 8 Dec 2026: delivery has resumed and the account looks nothing like
it did in September.** The account spending limit that had stopped everything is gone,
and `Air Light · Purchase (Copy)` has served every day since 4 December. `STOP_REASON`
is back to `null`; the page works the stop out from `CAMPS_ALL` and `DAILY_ALL` on its
own, so leave it null until Meta gives a reason again.

Lifetime spend is now **₹75,733.86 across 92 days and 11 campaigns** — more than five
times the ₹14,406.77 the account had taken when this report was last cut. The report now
prices **four** different things, not three.

| Group | spend | result | each |
|---|---|---|---|
| **Air Light** (new, 4 campaigns) | ₹52,975.45 | 102 purchases | **₹519.37** |
| Z-Bat Clinic | ₹10,135.73 | 11 ₹199 sessions | ₹921.43 |
| AI Bat Fit Quiz | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat | ₹5,929.98 | 2 purchases | ₹2,964.99 |

**Air Light is the story.** Four campaigns selling the Air Light bat direct have taken
70% of lifetime account spend and produced 102 purchases at ₹519.37. The `– Copy`
campaign is the only ACTIVE one and the only one delivering; `Air Light - Hook1` is the
workhorse across all four (₹40,877 of the ₹52,975 and 80 of the 102 sales).

**The quiz is finished.** All three quiz campaigns are PAUSED and have not spent since
21 September — still exactly ₹6,692.70 and 1,019 leads, unmoved across every refresh
since. `DAILY`, `REELS`, `PLACE` and `AGE` are quiz-only and are therefore **unchanged
by this refresh**; they still pass their own checks against each other. `DAILY` is
extended with explicit zero rows so its last row is `SNAP_DAY`, as the invariant
requires — see the note on that below.

**Dream Bat finally took a sale.** ₹2,981.94 over 8 days for 1 purchase, 24 site leads
and 72 adds to cart. The follow-up `Dream · No AI Bat Test` took another ₹2,948.04 for
1 purchase and 17 site leads. Between them that is **₹5,929.98 for two sales** — the
cart problem flagged in September has not been solved, it has just been paid for twice.

**`Clinic · Parel ₹199 (Copy)` spent ₹837.52 on 2–3 November and returned nothing** —
no purchase, no lead, no add to cart. It is the one blank in the result column and the
page now says so in its own words.

**Meta revised a September day 70 days later.** The clinic's 25 September row gained a
purchase (0 → 1) through late attribution. Spend, impressions, reach, clicks, page views,
adds to cart and leads on every September day are byte-identical to what was published
on 29 Sep — only that one conversion moved. **Re-pull whole months, not just recent days:
the ad-vs-day assertion is what caught this, and appending would have missed it.**

## The part-day really does move

Verified on this refresh, on `Air Light · Purchase (Copy)`, within a few minutes:

    campaign lifetime read #1   Rs 22,249.72
    sum of its daily rows       Rs 22,254.18
    campaign lifetime read #2   Rs 22,257.10

Same campaign, same day, three answers. 7 December moved ₹1.80 and 8 December ₹13.57
between an account-level read and a campaign-level read taken minutes apart; a second
account-level read then agreed with the campaign read exactly. This is precisely what
`SNAP_DAY` exists for. The figures in the file are one internally consistent snapshot:
daily rows, ad rows and the account total all agree at ₹75,733.86.

## The store pixel can no longer be back-filled

`PIXEL` still covers **8–29 September**, the days the quiz was running, and the page now
says so itself rather than letting a reader assume it spans the whole period.

`ads_get_dataset_stats` **only looks back 28 days**. The days between 30 September and
roughly 10 November can no longer be fetched from Meta at all, so that hole is permanent
unless it was captured at the time. Extending `PIXEL` with only the last 28 days would
have put a 41-day gap inside one table and summed two disjoint windows into a single
"Period" row, so it was left at its real window instead.

For context (not on the page, because it is not the quiz funnel): the store pixel
recorded **225 raw `Purchase` events between 11 Nov and 7 Dec**, against 88 purchases
Meta attributed to ads over the same days. The shop sells well beyond what the ads
are credited with — the same point the September cut made, at five times the volume.

## `DAILY` now carries 78 empty rows — a human should look at this

The invariant is explicit: **the last `DAILY` row must be `SNAP_DAY`**, and `SNAP_DAY`
is 8 December. `DAILY` is quiz-only and the quiz stopped on 21 September, so honouring
the invariant means 78 all-zero rows between them. The quiz day table is now 92 rows,
81 of them zero, and the quiz bar chart has 78 empty bars.

Nothing here is wrong — the totals, the cost per lead and the "dark for 78 days" note
all read correctly, and the invariant is doing its job. But it is ugly for a client, and
the obvious fix (scope the quiz sections to the quiz's own window and let the account
section carry the live story) is a design decision, not a refresh decision. **It was
deliberately not made here.**

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every
campaign on account `1811409506889048` is first-class (11 of them as at 8 Dec
2026, and the page counts them itself): `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.

**Leads and purchases are never blended.** The account sells four different
things — quiz leads, ₹199 clinic sessions, Dream Bats and Air Light bats — so each
group is priced in its own currency and there is deliberately no single
account-wide "cost per result". `CAMPS_ALL[i][5]` says which result kind a
campaign reports and `CAMPS_ALL[i][2]` which group it belongs to. **Adding a
product means adding one entry to `GROUPS`** (key, display name, what it sells,
and the singular/plural of its result) — the `air` group was added that way on
8 Dec 2026. Nothing else is group-specific.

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

**No sentence may carry a count or a campaign name written by hand.** This
refresh had to repair three that did: the masthead and the account intro both said
"six campaigns", the account total row said "All six", and the reach note named
campaigns 4 and 5 by index to explain two blank result cells — one of which had
since started spending and the other had taken its first sale, which left a
half-finished sentence on the live page. All four now derive from the arrays.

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
