# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep 2026 to 3 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 3 Dec 2026: the account spending limit was lifted, delivery came back on
1 October, and the account has since spent four times what it had.** Lifetime spend over
the reported window is now **₹66,952.78** against ₹14,406.77 at the last snapshot —
₹14,406.77 in September (unrevised), ₹16,949.38 in October, ₹35,124.09 in November and
₹472.54 on 1 December. `STOP_REASON` is back to `None`: the `account_spend_limit_reached`
substatus is gone and nothing is blocked at account level any more.

**Every campaign on the account now reads PAUSED.** The last day with any delivery was
1 Dec (₹472.54); 2 and 3 Dec are both empty. Because no campaign is ACTIVE, the page's
delivery-stop note stays silent on purpose — that note is for a campaign that is still
switched on and still serving nothing, which is a stop rather than a pause. This is a
pause. Do not hand-write a note about it.

## A new product line: Air Light

Five campaigns were added after the last snapshot, all purchase-optimised, and four of
them sell a bat the report had never seen:

| Campaign | Spend | Sales | Each | Ran |
|---|---|---|---|---|
| Air Light · Purchase | ₹21,613.12 | 31 | ₹697.20 | 14 Oct – 13 Nov |
| Air Light · Purchase (Copy) | ₹13,473.10 | 32 | ₹421.03 | 13 Nov – 1 Dec |
| Air Light · Purchase (Copy 2) | ₹8,898.50 | 17 | ₹523.44 | 21 – 26 Nov |
| Air Light · Bid Cap Test ₹340/₹320 | ₹209.65 | 2 | ₹104.83 | 20 – 22 Nov |
| Dream · No AI Bat Test | ₹2,948.04 | 1 | ₹2,948.04 | 28 Oct – 12 Nov |

**Air Light is the first thing on this account that sells at a sane cost.** As a line it
has taken ₹44,194.37 for **82 sales at ₹538.96**, and it is getting cheaper rather than
dearer: ₹697.20 on the original campaign, ₹421.03 on the copy that replaced it. Against
that, the quiz funnel's old problem is still visible elsewhere — Dream Bat as a group is
₹5,929.98 for **2 sales**, and the clinic ₹10,135.73 for 11 ₹199 sessions at ₹921.43 each.

`air` is a new `GROUPS` entry. **A genuinely new product line needs one**, or its
campaigns land in `CAMPS_ALL` with a group key nothing matches and vanish from the account
section. The account now prices four different things, so there is still deliberately no
single account-wide "cost per result".

**One creative is carrying Air Light.** Merged across its four campaigns, `Air Light -
Hook1` has taken ₹36,130.57 for **70 of the 82 sales** (₹516.15 each); `Hook3` ₹6,352.73
for 9 (₹705.86); `Hook2` and `Hook4` have ₹636.25 between them and **no sale at all**.
The ₹340/₹320 bid-cap test is too small to read — ₹209.65 and 2 sales across four ads.

**`Clinic · Parel ₹199 (Copy)` was switched on for the first time** (2–3 Nov) and spent
₹837.52 for 42 page views and **no session**. It is the one blank left in the result
column, and the page works that out for itself rather than being told which row is blank.

## The quiz has not moved at all

**All three quiz campaigns are PAUSED and none has spent since 21 September** — now
eleven refreshes at exactly ₹6,692.70 and 1,019 leads, with not even a late-attributed
lead moving. September's campaign totals are unrevised to the paisa. `DAILY`, `REELS`,
`PLACE` and `AGE` are therefore byte-identical to the last snapshot; only the zero rows
that carry `DAILY` forward to `SNAP_DAY` are new.

The quiz is now **73 days dark**, and non-quiz spend is ₹60,260.08 against the quiz's
₹6,692.70 — so this report describes an ever smaller share of what the account is doing.
The page says all of this itself from `CAMPS` status and the `DAILY` rows; do not
hand-write it.

**The store pixel window is frozen at 8–29 September.** `ads_get_dataset_stats` refuses a
`start_time` more than 28 days old, so every October and November day has aged out and
can never be fetched. `PIXEL` keeps the contiguous September window rather than being
extended with a hole in the middle, and the page reads the window off `PIXEL`'s own first
and last rows and explains the gap in its own words. The quiz stopped spending long before
that window closed, so the funnel rates in the table are still the ones the quiz earned.

**Five day rows carry a conversion with no spend and no impressions** — late attribution,
not an error. They are kept because dropping them would lose real events:

    Quiz · Website Leads        10 Sep   4 adds to cart, 1 lead
    Dream Bat · Direct sales     2 Oct   2 page views
    Dream · No AI Bat Test      14 Nov  10 adds to cart, 1 lead
    Air Light · Purchase (Copy) 23 Nov   1 add to cart
    Air Light · Purchase (Copy)  2 Dec   1 add to cart

The account-level daily pull omits days with no spend entirely, so two of these have no
account row to reconcile against. Spend and impressions still match the account's own
daily figures on all 87 days.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every
campaign on account `1811409506889048` is now first-class: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.

**A new product line needs a new `GROUPS` entry.** `CAMPS_ALL[i][2]` is a group key, and
the account section is built by iterating `GROUPS` — a campaign whose key matches no group
is simply invisible. `air` was added for the Air Light bats in December 2026.

**Leads and purchases are never blended.** The account sells four different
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
| `CAMPS_ALL` | `[id, label, group, status, daily budget, result kind, reach]`, **append only** |
| `DAILY_ALL` | `[campIdx, date, spend, impressions, reach, link clicks, lpv, cart adds, purchases, leads]` |
| `ADS_ALL` | the same columns as `DAILY_ALL` from `spend` on, with `[name, campIdx, status]` in front |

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
`start_time`/`end_time`; max lookback 28 days. **That limit is hard and it loses days
permanently** — the tool rejects a `start_time` older than 28 days, so any day that ages
out between refreshes can never be recovered. `PIXEL` is append-only in practice: keep
whatever contiguous window it already holds rather than replacing it with a shorter one,
and never splice a newer window on after a gap, because the funnel's `Period` row would
then total two windows with a hole between them. The page reads the window off `PIXEL`'s
first and last rows and says so itself when it does not reach `SNAP_DAY`. Events are stamped **−07:00**, and
an IST day D is the 24 buckets from (D−1) 12:00 through D 11:00. These counts
cover all site traffic, not only visitors from ads, so they run ahead of the Meta
lead count — the page says so.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.

Nothing in the page's copy is written by hand, and two places that quietly broke that
rule were fixed in December 2026: the account intro and the campaign-table total row
counted campaigns as the word "six", and the note explaining the blanks in the result
column named campaign indexes 4 and 5. Both now compute what they say, so adding a
campaign or selling a first unit cannot leave the prose lying.
