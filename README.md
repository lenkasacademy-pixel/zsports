# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep 2026 – 31 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 31 Dec 2026: the spending limit is gone and the account has spent
₹95,903.79 — but the quiz has not run since 21 September.** The account spending limit
that stopped everything in late September was raised or removed; delivery resumed on
14 October and has continued through December. `STOP_REASON` is back to `None`.

**Every campaign now reads PAUSED, and one of them spent money today anyway.**
`Air Light · Purchase · Oct 2026 – Copy` (`120253876814030067`) reports
`effective_status: PAUSED` with delivery `off`, and still took **₹157.66 on 31 December**
after ₹1,181.39 on the 30th. This is exactly the trap this README has warned about since
September — *a PAUSED status does not mean a campaign is finished; always re-pull the
days.* Most likely it was paused this morning after spending. Because no campaign is
ACTIVE, the page's delivery-stop note correctly stays silent: nothing is stopped, it is
all deliberately paused.

**A whole new product line appeared: Air Light.** Four campaigns have taken
**₹73,145.38 for 150 purchases, ₹487.64 each** — more than five times what the quiz ever
spent, and now 76% of all account spend. `Air Light · Purchase · Oct 2026 – Copy` is the
best of them at ₹424.24 a sale on ₹42,424.11. They needed a fourth entry in `GROUPS`
(`key:"air"`); a campaign whose group key matches no `GROUPS` entry is silently dropped
from the account view, so that entry is not optional.

**The quiz is frozen — nine refreshes at exactly ₹6,692.70 and 1,019 leads.** Not even a
late-attributed lead has moved. Its last day with delivery was 21 September. The
quiz-only arrays (`DAILY`, `REELS`, `PLACE`, `AGE`) are therefore unchanged, and they
still reconcile against each other and against the three quiz campaigns in `DAILY_ALL`.

**`SNAP_DAY` is 31 Dec, and the quiz has no row for it.** The part-day guard exists to
stop an unsettled day setting a headline; the quiz has no unsettled day, because it has
not delivered in 101 days. Padding `DAILY` out to 31 December with 93 zero rows would
have made the page report the quiz as a 115-day run and filled its chart with empty bars —
a worse distortion than the one the rule guards against. So the quiz sections cover the
quiz's own run and `PART` is `null`, which the page already handles everywhere, and the
footer says so in its own words. **The moment the quiz delivers again, `DAILY` must be
extended to `SNAP_DAY` and the invariant applies as written.**

**The clinic and Dream Bat both stopped.** The clinic closed at ₹10,135.73 across two
campaigns for 11 sessions (₹921.43 each), last delivery 12 October. Dream Bat closed at
₹5,929.98 across two campaigns for **2 sales** — the ₹199-clinic funnel's old cart problem,
still unsolved, now on ₹5,930 of spend. `Clinic · Parel ₹199 (Copy)` took ₹837.52 over two
days in November without a single sale.

**The store pixel could not be refreshed.** `ads_get_dataset_stats` allows a maximum
28-day lookback, so 30 Sep – 3 Dec can no longer be read and never will be. Appending only
the 28 days that are available would leave a 64-day hole in a day-by-day table whose
"Period" row sums every row shown, mixing September quiz traffic with December bat-sales
traffic and producing quiz start and completion rates that mean nothing. `PIXEL` is
therefore left at its September window, which is the window the quiz actually ran in.
For reference, the 28 days to 31 Dec carried 30,314 page views, 441 quiz starts,
157 leads, 2,356 adds to cart, 954 checkouts and **224 purchases** — the shop is busy, it
is simply not the quiz. **Whether the funnel section should become an all-site funnel with
its own date range is a page change, not a refresh, and needs a human.**

Note the event timestamps are stamped **−08:00** in December, not −07:00: the source
switched off daylight saving. An IST day is still the same 24 real hours, so the bucket
window shifts by one — `(D−1) 11:00` through `D 10:00` on a −08:00 stamp.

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
