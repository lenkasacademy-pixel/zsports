# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 22 Dec 2026: delivery resumed, and the account has moved on from the
quiz.** The spending limit that stopped it in September was cleared and the account has
taken a further **₹67,796.81** since, bringing lifetime spend to **₹82,203.58**.
Almost all of it went to a product line that did not exist at the last snapshot:
**Air Light**, four purchase campaigns that have spent **₹59,445.17 for 113 sales
(₹526.06 each)**. `STOP_REASON` is now `None` - Meta reports no spend-limit block.

| Product line | Campaigns | Spend | Results | Each |
|---|---|---|---|---|
| Air Light (bats, direct) | 4 | ₹59,445.17 | 113 sales | **₹526.06** |
| Z-Bat Clinic (₹199 sessions) | 2 | ₹10,135.73 | 11 sessions | ₹921.43 |
| AI Bat Fit Quiz (leads) | 3 | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat (bats, direct) | 2 | ₹5,929.98 | 2 sales | ₹2,964.99 |

By month: Sep ₹14,406.77 (9 purchases), Oct ₹16,949.38 (18), Nov ₹35,124.09 (67),
Dec to the 21st ₹15,723.34 (32). The best Air Light line is
`Air Light - Hook1`; in the live campaign it has taken ₹16,707.66 for 42 sales at
**₹397.80**, the cheapest sale on the account at any volume.

**The quiz has not spent since 21 September.** Three months of `DAILY` rows are now
explicit zeros. It closes at ₹6,692.70 and 1,019 leads, unchanged across every refresh
since - not even a late-attributed lead has moved. `PLACE` and `AGE` are byte-identical
to the last snapshot for the same reason, and both still reconcile exactly.

> **The report is named after a campaign that is dead.** The page is titled around the
> AI Bat Fit Quiz and its placement, age and pixel sections are quiz-only, because the
> quiz is the only funnel with site events behind it. The quiz is now 8% of lifetime
> spend. The account section above it carries all eleven campaigns, so nothing is
> hidden - but whether the quiz should keep the detailed sections while Air Light gets
> only a campaign row is a product decision, not a refresh decision. Flagged, not acted on.

**Delivery has stalled again since 18 December.** The live campaign took ₹1,189.60 on
the 18th, then ₹19.38, ₹0.00 and ₹0.01 on the 19th-21st, and nothing yet on the
22nd. This time Meta gives **no** reason: the ad set is ACTIVE with a ₹400 bid cap and
only a `common_campaign_marketing_message_subscriber_pool_automation_off` warning, which
is not a delivery blocker, and the activity log records no status or budget change since
10 December - only an **Account billed ₹1** event at 6:43 am on the 22nd, which looks
like a payment retry. **Check the payment method and prepaid balance in Ads Manager.**
Because the trailing days are ₹0.01 rather than exactly zero, the page's own stop
detector only counts the 22nd; read the daily bars, not just the note.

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
