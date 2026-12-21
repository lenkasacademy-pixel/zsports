# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Snapshot **21 December 2026, 8:10 am IST** (`SNAP_TS`), `SNAP_DAY` = `2026-12-21`.

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 21 Dec 2026: the account came back, moved on to a different product,
and has just gone quiet again.** The spending limit that stopped everything in late
September was lifted — Meta no longer reports `account_spend_limit_reached` on any
campaign, so `STOP_REASON` is now `None`. Lifetime account spend is **₹82,203.57**,
up from ₹14,406.77, across eleven campaigns.

**Nothing has served since 19 December.** The one ACTIVE campaign
(`Air Light · Purchase · India · ₹1,000/day · Oct 2026 – Copy`, ₹1,200/day) reports
delivery `active` with substatus `active` and a full ₹1,200 of budget remaining, yet it
took ₹19.38 on the 19th, nothing on the 20th and nothing by 8:10 am on the 21st. There
is **no substatus explaining it this time**, and the activity log holds exactly one event
since 10 December: *Account billed, ₹1,943, 20 Dec 6:54 am* (Meta, no actor). So it looks
like a billing stop rather than a decision — check the payment method first. The page
works this out from `CAMPS_ALL` status and `DAILY_ALL` and says it in its own words.

**The account is now an Air Light bat business.** Four `Air Light · Purchase` campaigns
have taken **₹59,445.16 for 113 purchases, ₹526.06 each** — more than the quiz, the
clinic and Dream Bat put together. `GROUPS` has a fifth entry, `air`, for them.

| Group | Spend | Result | Each |
|---|---|---|---|
| Air Light | ₹59,445.16 | 113 purchases | **₹526.06** |
| Z-Bat Clinic | ₹10,135.73 | 11 sessions | ₹921.43 |
| AI Bat Fit Quiz | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat | ₹5,929.98 | 2 sales | ₹2,964.99 |

**Dream Bat's cart problem did not go away.** Across both Dream campaigns ₹5,929.98 has
bought 170 adds to cart and 41 site leads for **two sales**. The `No AI Bat Test` variant
was meant to test whether the quiz was the blocker; it spent ₹2,948.04 over six days for
one purchase, so it was not the quiz.

**`Clinic · Parel ₹199 (Copy)` is the only campaign with spend and no result** — ₹837.52
over 2 and 3 November, no sessions. The old note that it "was built and never switched
on" is gone: it was switched on. That sentence used to be pinned to `CAMPS_ALL[4]` and
`CAMPS_ALL[5]` by index; it is now worked out from the data, because the campaign list
grows and the indexes move under it.

**All three quiz campaigns have been dark since 21 September** and have not moved by a
paisa in three months — still exactly ₹6,692.70 and 1,019 leads, and not even a
late-attributed lead. `DAILY` therefore carries 91 explicit zero rows from 22 September
through to `SNAP_DAY`, which keeps the "last `DAILY` row must be `SNAP_DAY`" invariant
but makes the quiz day chart a long dead tail. **That is worth a human decision**: the
alternative is to stop the quiz series at its own last live day, which would break the
invariant.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every
campaign on account `1811409506889048` (eleven as of 21 Dec 2026) is now first-class: `CAMPS_ALL`,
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

**The 28-day cap has now bitten.** `PIXEL` covers 8–29 Sep 2026 and those days are
long past Meta's lookback, so the series **cannot be extended** — the earliest
start_time the API will take is 28 days ago. `PIXEL` is therefore left exactly as it
was, and the funnel note now says so, naming its own window off `PIXEL`'s first and
last rows. Do not append a recent 28-day block to it: the table carries one `Period`
total, and two disjoint windows summed into one row would be worse than a short
window that says what it is.

**The local-time offset is not fixed at −07:00.** That was US daylight time. The
dataset now stamps at **−08:00**, so from 1 November an IST day D is the 24 hourly
buckets from (D−1) **11:00** through D **10:00**, not 12:00 through 11:00. Read the
offset off the `start_time`/`end_time` the response echoes back rather than assuming
it. (A `granularity: "day"` pull buckets to that local day, not to IST, so it cannot
be used for `PIXEL` at all.)

For the record, the store pixel over the 28 local days 23 Nov – 20 Dec: 24,965 page
views, 375 quiz starts, 1,679 adds to cart, 708 checkouts and **136 purchases** — the
shop is busy even on the days the ads are dark.
