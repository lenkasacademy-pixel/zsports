# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep 2026 → 20 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 20 Dec 2026: delivery resumed on 1 October and the account has moved
on to a different product.** The spend limit that stopped it in late September was
raised; the account has since taken **Rs 82,203.57** lifetime (was Rs 14,406.77 at the
last snapshot) across 104 calendar days and **11 campaigns**. `STOP_REASON` is now
`null` — Meta reports no spend-limit substatus on any campaign.

**The account's main line is now "Air Light", not the quiz.** Four Air Light purchase
campaigns have taken **Rs 59,445.16 for 113 purchases, Rs 526.06 each** — 72% of all
spend ever made on this account. Only one campaign is ACTIVE:
`Air Light · Purchase · India · Rs 1000/day · Oct 2026 – Copy` on a Rs 1,200/day budget,
delivery `active`, Rs 28,723.89 and 63 purchases to date.

| Line | Campaigns | Spend | Result | Each |
|---|---|---|---|---|
| Air Light | 4 | Rs 59,445.16 | 113 purchases | **Rs 526.06** |
| Z-Bat Clinic | 2 | Rs 10,135.73 | 11 sessions | Rs 921.43 |
| AI Bat Fit Quiz | 3 | Rs 6,692.70 | 1,019 leads | Rs 6.57 |
| Dream Bat | 2 | Rs 5,929.98 | 2 sales | Rs 2,964.99 |

**The quiz has not moved and will not.** Nine refreshes now at exactly Rs 6,692.70 and
1,019 leads, with no late-attributed lead. All three quiz campaigns are PAUSED and
none has spent since 21 September. The quiz-only arrays (`DAILY`, `REELS`, `PLACE`,
`AGE`) were re-pulled in full on this refresh and came back **identical to the paisa**,
including `PLACE_DRIFT` at -0.01. Instagram still returns no rows at all.

**Dream Bat's cart problem got worse, not better.** Across both Dream campaigns
(`Direct sales` and the October `No AI Bat Test`) the account has now spent
Rs 5,929.98 for 170 adds to cart, 41 site leads and **2 sales**. That is the same
funnel leak the September note flagged, with four times the spend behind it.

**Two things to watch on the live campaign.** 18 Dec took Rs 1,189.60; **19 Dec took
Rs 19.38 and 20 Dec nothing at all by 8:00 am IST**. Meta reports the campaign as
delivering normally and gives no spend-limit reason, so this may be ordinary pacing
or the start of another stop — 19 Dec is also still inside Meta's ~48h revision
window and may yet be restated upward. Worth a look in Ads Manager.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every campaign
on account `1811409506889048` — 11 of them as of 20 Dec 2026 — is first-class: `CAMPS_ALL`,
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

**The last `DAILY` row must be `SNAP_DAY` — while the quiz is running.** The page
treats that day as still accruing: it is shown separately, labelled "so far", and
excluded from every headline total and from the blended cost per lead. That is the
guard against Meta's ~48h revisions — a part-day must never set a headline number.

**Since 20 Dec 2026 that invariant is deliberately not met, and here is why.** The
quiz stopped on 21 September. `DAILY` is quiz-only, so extending it with ~80 zero
rows up to today would not protect anything — there is no accruing quiz day — but it
*would* corrupt the quiz prose, because `NDAYS` feeds sentences like "Rs 6,692.70
over N full days" and the day span under the quiz heading. The quiz would be
reported as a 100-day campaign that spent nothing for 80 of them.

So `DAILY` ends at its own last day (29 Sep) while `SNAP_DAY` is today. `PART` then
resolves to `null`, which the page already handles everywhere it reads it — the KPI
notes fall back to "across the period" instead of "today so far". The account view,
which *is* still live, carries the real part-day through `ALL_DAYS` and `DAILY_ALL`.

**Restore the invariant the day the quiz runs again**: append its live day to `DAILY`
and the guard switches itself back on with no other change.

**`PLACE_DRIFT` is -0.01 and has not moved.** Re-verify it rather than assuming: this
refresh re-pulled every quiz breakdown and reproduced all four arrays exactly.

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

**`PIXEL` stops at 29 Sep 2026 and cannot be brought forward.** `ads_get_dataset_stats`
will not look back more than 28 days, so everything between 30 Sep and roughly three
weeks ago is permanently unavailable — it was not captured while it was in range.
Appending only the last 28 days would splice a block of December traffic onto a
September series with a ten-week hole in the middle, under a heading that reads as the
quiz funnel, so this refresh left `PIXEL` alone. It is a record of the quiz window and
should be read as one. If store-side events matter again, start a fresh array with its
own date range rather than extending this one, and capture it weekly so it never falls
out of the window again.
