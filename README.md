# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 15 Dec 2026: the spending limit was lifted, the account ran for
ten more weeks, and everything is now paused.** The `account_spend_limit_reached`
stop recorded at the 29 Sep snapshot is over — delivery resumed on 1 Oct and the
account has taken **₹77,659.49** lifetime, up ₹63,252.72 since that snapshot.
Every one of the eleven campaigns now reads PAUSED with delivery `off`; the last
day with any delivery was **14 Dec** (₹53.51). `STOP_REASON` is back to `null`,
as the README directs once delivery resumes, and with no ACTIVE campaign left the
page's stop-detection note correctly renders nothing.

**Five campaigns were added after the last snapshot**, all selling bats direct:
four `Air Light` campaigns (Oct/Nov, ₹54,901.08 and **104 purchases**, ₹527.90
each — far and away the biggest line on the account) and `Dream · No AI Bat Test`
(₹2,948.04, 1 purchase). Air Light needed a fourth entry in the page's `GROUPS`
list, since the account now sells four different things rather than three.

**All three quiz campaigns read PAUSED and none has spent since 21 September** —
still exactly ₹6,692.70 and 1,019 leads, unmoved across the whole gap, with not
even a late-attributed lead shifting. They also read PAUSED on 20 and 21 September
while spending, so do not assume a PAUSED status means a campaign is finished —
always re-pull the days, and re-pull the days either side of the last snapshot too
(Meta revised both of those days up by ₹0.28 after they were published). The page
works all of this out from `CAMPS` status and the `DAILY` rows and says it in its
own words — do not hand-write a note about it. It now reports the quiz as dark for
85 days, which means the quiz day table carries 85 zero rows; worth deciding
whether the quiz sections should be archived rather than kept rolling.

**Dream Bat · Direct sales** closed at ₹2,981.94 over 8 days: 454 landing page
views, 72 adds to cart, 24 site leads and **one purchase**. The clinic is at
₹10,135.73 across both its campaigns for **11 sessions** (₹921.43 each); the
`(Copy)` campaign finally spent ₹837.52 on 2–3 Nov and returned nothing.

**The store pixel cannot be back-filled.** `ads_get_dataset_stats` has a hard
28-day lookback, so 30 Sep – 16 Nov is unrecoverable. Rather than leave a seven-week
hole in `PIXEL` — or mix post-quiz traffic into a quiz funnel — the array stays on
the window the quiz actually ran in. The 29 Sep row was dropped: it was captured
part-way through that day and can never be completed, and with `SNAP_DAY` moved it
would otherwise have been silently counted as a full day.

Non-quiz spend on this account is now ₹7,714.07, more than the quiz has ever
spent (₹6,692.70). When the quiz is dark, this report describes a smaller and
smaller share of what the account is doing — worth saying to the client rather
than letting the page look idle.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All eleven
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
