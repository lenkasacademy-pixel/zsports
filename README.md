# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 16 Dec 2026: delivery came back on 1 October and the account has
spent 5.4x what it had at the last snapshot.** Lifetime account spend is
**₹77,659.49** against ₹14,406.77 on 29 September. The account spending limit that
had stopped everything was raised or removed at some point after 26 September —
`STOP_REASON` is no longer `account_spend_limit_reached`.

**The account has moved on to a new product, Air Light.** Four Air Light purchase
campaigns have taken **₹54,900.70 for 104 purchases, ₹527.90 each** — more than
two thirds of everything this account has ever spent, and the only line selling at
any scale. They are tracked as a fourth group, `airlight`, alongside `quiz`,
`clinic` and `dream`.

**Only one campaign is ACTIVE** — `Air Light · Purchase · India · ₹1000/day ·
Oct 2026 – Copy` on ₹1,200/day. It served nothing on 15 or 16 December because
**it was switched off by hand on 14 December at 7:20 pm (Ads Manager app, actor
Abhijeet Lenka) and switched back on at 8:09 am on 16 December (Power Editor)** —
nine minutes after this snapshot was taken. The page says so itself from
`STOP_REASON`; do not hand-write that note.

**The quiz has not moved at all.** Nine refreshes now at exactly ₹6,692.70 and
1,019 leads — not even a late-attributed lead. All three quiz campaigns read
PAUSED. The quiz-only arrays (`DAILY` spend/leads, `REELS`, `PLACE`, `AGE`) are
unchanged; `DAILY` only gained zero rows so its last row is still `SNAP_DAY`.

**The shop keeps selling without the quiz.** Over the 28 days to 16 December the
store pixel recorded 26,132 page views, 1,831 adds to cart, 759 checkouts and
**151 purchases**, plus 381 quiz starts and 134 leads from organic traffic alone.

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
| `CAMPS_ALL` | `[id, label, group, status, dailyBudget, resultKind, lifetimeReach]` |
| `DAILY_ALL` | `[campIdx, date, spend, impressions, reach, linkClicks, lpv, atc, purchases, leads]` |
| `ADS_ALL` | `[name, campIdx, status, spend, impressions, reach, linkClicks, lpv, atc, purchases, leads]` |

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

**`PIXEL` stays on the quiz's own window (8–29 Sep) and cannot be extended.**
Meta retains dataset event stats for **28 days only**, so October and early
November can never be re-pulled — that data is gone for good. Appending only the
last 28 days would leave a seven-week hole in the middle of the table and make
the "Period" row the sum of two disjoint windows, which would read as a real
figure and is not one. The page now states the window it covers and says why,
from `PIXEL`'s own first and last dates. If the store funnel matters going
forward, the fix is to snapshot `ads_get_dataset_stats` on a schedule, not to
backfill.

## `STOP_REASON` is now an object

It used to be the plain string `"account_spend_limit_reached"`. It is now
`{kind, ...}` so the page can tell a billing stop from a deliberate pause:

    {kind: "manually_paused", pausedOn: "...", resumedOn: "..."}
    {kind: "account_spend_limit_reached"}
    null

A plain string is still accepted and read as `kind`. **This matters because the
stop note used to assert "Nobody paused anything — the activity log shows no
status or budget change" unconditionally**, which was false the moment somebody
did pause something. That sentence is now behind the `kind` check. Always read
the activity log before setting it.
