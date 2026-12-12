# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 12 Dec 2026: the spending limit was cleared, the account spent
₹77,605.98 across 96 days, and every campaign is now paused.** The
`account_spend_limit_reached` stop that held the account from 26 Sep cleared on
its own: delivery resumed **1 Oct** and ran to **9 Dec** — 59 spending days out
of the 70 in that span, plus the 17 in September. Lifetime account spend has gone
from ₹14,406.77 to
**₹77,605.98** — a 5.4× account, built almost entirely on a product line that
did not exist at the last refresh. `STOP_REASON` is therefore **`null`**: all
eleven campaigns read PAUSED, so the current stop is a decision, and the page
works that out for itself from `CAMPS_ALL` status and `DAILY_ALL`.

| Product line | Campaigns | Spend | Result | Each |
|---|---|---|---|---|
| Air Light bats | 4 | ₹54,847.57 | 103 purchases | ₹532.50 |
| ₹199 clinic sessions | 2 | ₹10,135.73 | 11 purchases | ₹921.43 |
| AI Bat Fit Quiz | 3 | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat | 2 | ₹5,929.98 | 2 purchases | ₹2,964.99 |

**Air Light is now the account.** Four campaigns, ₹54,847.57 — 71% of everything
the account has ever spent — and 103 purchases at ₹532.50. It is the only line
on the account that has ever bought a result at a sane price at volume. The best
of the four (`Air Light · Purchase (Copy)`, ₹24,126.29) is at ₹455.21 a sale; a
bid-cap test at ₹209.65 bought 2 sales at ₹104.83, which is a small sample but
the cheapest number on the page. `Air Light - Hook1` carries the line: ₹41,127
of the ₹54,848 and 81 of the 103 sales.

**The quiz has not moved for a ninth refresh** — still exactly ₹6,692.70 and
1,019 leads, last spend 21 September, now 81 days dark, not even a
late-attributed lead. The quiz-only sections (placement, age, pixel) therefore
describe a funnel that has been switched off for most of the reporting window.
That is now **9% of account spend**: when the client reads this page, the
account view at the top is the report, and the quiz detail below it is history.
Worth saying out loud rather than letting the page look like a quiz report.

**Dream Bat finally converted, barely.** Two campaigns, ₹5,929.98, **2
purchases** (₹2,964.99 each) — the old cart problem, confirmed over more spend
rather than solved. `Clinic · Parel ₹199 (Copy)` spent ₹837.52 over 2 Nov–3 Nov
and bought **nothing at all**, with no adds to cart and no site leads behind it
either; the page names it in the account-table footnote on its own.

**The quiz day table is now 81 zero rows long.** `DAILY` carries one row per day
from 8 Sep to `SNAP_DAY`, and the quiz stopped on 21 Sep, so the day-by-day
section renders a long tail of ₹0.00 days. That is honest and it is what the
one-row-per-day invariant requires, but if the quiz stays dark much longer the
page probably wants a collapse for runs of dead days — a layout change, not a
data change, and a human's call.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All
campaigns on account `1811409506889048` are now first-class: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.
The count is not fixed: eleven campaigns have run by 12 Dec 2026, and both the
account-table total row and the account intro take it from `CAMPS_ALL.length`,
so adding a campaign needs no prose edit.

**Leads and purchases are never blended.** The account sells four different
things — quiz leads, ₹199 clinic sessions, Dream Bats and Air Light bats — so
each group is priced in its own currency and there is deliberately no single
account-wide "cost per result". `CAMPS_ALL[i][5]` says which result kind a
campaign reports, and `CAMPS_ALL[i][2]` puts it in a group. Adding a product
line = one more entry in `GROUPS` (`air` was added on 11 Dec 2026 for the Air
Light bats) with its `name`, what it `sells`, and the singular/plural of its
`unit`; the tiles, the per-campaign pricing and the intro sentence all follow.

**The account-table footnote is derived too.** It names the campaigns whose
result cell is blank (never spent) and the ones that read "none" (spent, no
result), with their spend and whatever adds to cart and site leads they did get.
On 11 Dec 2026 that sentence had been hand-written for an earlier shape of the
account and had gone both stale and ungrammatical; it now comes out of
`cSpend`/`cRes` over `CIDX`, so it rewrites itself as campaigns start spending
or finally convert. Same rule as everywhere else on this page: no hand-written
prose about the data.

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
`start_time`/`end_time`; max lookback 28 days. These counts cover all site
traffic, not only visitors from ads, so they run ahead of the Meta lead count —
the page says so.

**The stamp offset moves with US daylight saving, so the IST-day rule is not
fixed.** The `PIXEL` rows (8–29 Sep 2026) were built when the endpoint stamped
buckets **−07:00**, where an IST day D is the 24 buckets from (D−1) 12:00 through
D 11:00 — that is the convention those rows are in and it must not be
recalculated. As of the 12 Dec 2026 pull the endpoint stamps **−08:00** (US
daylight saving ended on 1 Nov), so the same IST day D is now the 24 buckets from
(D−1) 11:00 through D 10:00. Read the offset off the response's own `start_time`
/ `end_time` before mapping buckets to IST days; do not assume −07:00.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.

**The 28-day lookback loses days permanently.** `PIXEL` is pinned to 8–29 Sep
2026, the quiz's own live window. By the 12 Dec 2026 refresh the API would only
serve 14 Nov – 11 Dec, so **30 Sep – 14 Nov is past recall and can never be
backfilled** — there is no archive behind this endpoint. The rows that exist were
captured while the quiz was running and must be kept as captured; do not drop
them to make the window match the rest of the page, and do not splice a recent
window onto the end, because a gap in the middle of a day table reads as a
traffic collapse. The page now says in its own words that the rows stop short of
the snapshot and why — it compares the last `PIXEL` date with `SNAP_DAY`, so the
sentence disappears by itself if the windows ever line up again.

For the record, the window available on 12 Dec 2026 (14 Nov – 11 Dec, −08:00
calendar days, **not** the page's IST-day convention) totals PageView 32,460 ·
ViewContent 19,613 · AddToCart 2,281 · InitiateCheckout 925 · BatFitStarted 439 ·
Purchase 217 · Lead 156 · ClinicBookOpened 47 · ClinicSlotPicked 21 · Schedule 6.
The shop is still selling steadily — 217 purchases in 28 days, including 1 each
on 9 and 10 Dec after the ads stopped — and 439 quiz starts came from organic
traffic alone. Not written into `PIXEL`, because it is a different day convention
and a different funnel from the quiz rows above it. (The 11 Dec pull read
PageView 33,472 · BatFitStarted 441 · Lead 146 · AddToCart 2,387 · Purchase 228
over 13 Nov – 10 Dec; the windows differ by a day at each end, so the two are not
directly comparable.)
