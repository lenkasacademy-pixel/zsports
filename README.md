# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | 8 Sep – 1 Dec 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 1 Dec 2026: delivery came back. The account has spent ₹66,734.45
lifetime and Air Light is still the whole story.**

The account spending limit that held delivery down at the September snapshot no
longer binds. Month by month, from `DAILY_ALL`:

| Month | Spend | Days with delivery |
|---|---|---|
| September (from the 8th) | ₹14,406.77 | 17 of 23 |
| October | ₹16,949.38 | 24 of 31 |
| November | ₹35,119.12 | 28 of 30 |
| December (1st, part-day) | ₹259.18 | 1 |

`STOP_REASON` stays `None`.

> **Correction.** The previous cut's README put October at ₹18,477 and November at
> ₹49,898. Both were wrong, and neither reconciled against that same cut's own
> `ACCOUNT_SPEND` of ₹65,254.35 — the three months as stated summed to ₹82,782.
> The table above is computed from `DAILY_ALL` and sums to `ACCOUNT_SPEND`
> exactly. The page itself was never affected; it never used those numbers.

**Air Light is the largest thing on this account.** Four campaigns under that name
have taken **₹43,976 for 80 purchases, ₹549.70 each** — more than the quiz, the
clinic and Dream Bat put together. It is carried as a fourth `GROUPS` entry
(`airlight`), so the account tiles price it in its own currency alongside the
others. The page's own figures:

| Line | Spend | Result | Each |
|---|---|---|---|
| Air Light | ₹43,976 | 80 purchases | **₹549.70** |
| Z-Bat Clinic | ₹10,136 | 11 sessions | ₹921.43 |
| AI Bat Fit Quiz | ₹6,693 | 1,019 leads | ₹6.57 |
| Dream Bat | ₹5,930 | 2 sales | ₹2,964.99 |

The clinic gained an **eleventh** session this refresh without spending anything —
late attribution onto days that are months old, which is why the whole window is
re-pulled rather than appended to.

**The quiz has not spent a rupee since 21 September — now 71 days.** All three quiz
campaigns are still PAUSED at exactly ₹6,692.70 and 1,019 leads, with not even a
late-attributed lead moving. `DAILY`, `REELS`, `PLACE` and `AGE` are therefore
unchanged by this refresh; `DAILY` only gains zero rows so that its last row is
still `SNAP_DAY`. The quiz remains the cheapest result on the account by two
orders of magnitude, and it is switched off.

**The late-November stall has resolved itself — the bid cap was a throttle, not a
wall.** The previous cut reported delivery dead since 29 Nov and pointed at the
₹400 bid cap set on `Air Light · Purchase (Copy)`'s ad set on **26 Nov at 9:49 am**
(Abhijeet Lenka, Power Editor; `Copy 2` was switched off from the iOS app at
7:13 am the same day). The decay was real — ₹1,215 on the 26th, ₹175 on the 27th,
₹1.04 on the 28th, nothing on the 29th — but **the 30th took ₹1,220.92 for 5,643
impressions and one purchase**, and 1 Dec is serving again (₹259.18 so far at the
snapshot). So the campaign spent four days finding the auction at ₹400 rather than
being locked out of it.

It is still worth watching: ₹1,220.92 against a ₹1,500/day budget is the first
full day it has used most of its allowance since the cap went on, and the two
dead days in the middle of a live campaign are not free. If the pattern repeats,
raise the cap.

Because the page cannot read the activity log, it never names a cause it cannot
see: the stop note states what the arrays show and points at the bid and budget
settings. With the 30th and 1 Dec both serving, the trailing-dead-day detector
finds no stop and the note does not render at all — as designed, it cleared itself.

**Worth knowing:** the store pixel still records sales with no ad spend behind
them. The shop keeps selling; it is the advertising that keeps stopping.

## Two defects fixed in this refresh

Both were introduced by the previous cut and are visible to the client:

1. **Campaign and ad names rendered as `Air Light \u00b7 Purchase`.** The names in
   `CAMPS`, `CAMPS_ALL` and `ADS_ALL` had been written with a doubled backslash, so
   the JS string held a literal `\u00b7` instead of a `·`. Every row of the account
   table and every creative table showed it. The arrays now carry the real
   characters, as they did up to 29 Nov. **If you generate these arrays with a
   script, do not `json.dumps` with `ensure_ascii=True` into a JS source file.**
2. **The account table's total row disagreed with its own rows by ₹1,480.**
   `ACCOUNT_SPEND` and `ALL_DAYS` are baked constants and had not been moved with
   the data, so the footer showed the previous snapshot's total under eleven
   refreshed rows. Both are now derived from `DAILY_ALL`: `ACCOUNT_SPEND` is the sum
   of every row including `SNAP_DAY`, which is what makes it equal the sum of the
   campaign rows, and `ALL_DAYS` runs 8 Sep – 1 Dec. **Move all four of
   `SNAP_DAY`, `SNAP_TS`, `ACCOUNT_SPEND` and `ALL_DAYS` together, every time.**

Two hand-written sentences that had gone stale were also made computed, so they
cannot go stale again: the footer label said "All six" above eleven campaigns, and
the result-column note named two fixed campaigns as blanks when only one still is
(Dream Bat booked its first sale). Both now read off `CAMPS_ALL` and `DAILY_ALL`.

## The store pixel has a 28-day wall, and October fell through it

`ads_get_dataset_stats` will not return anything older than **28 days**. Because
nobody refreshed between 29 September and today, the pixel data for
**30 Sep – 2 Nov is gone for good** — it can never be recovered.

`PIXEL` is therefore left exactly as it was: the 8–29 September block it was built
for. Appending the 3–30 November window that *is* still available would put a
34-day hole in the middle of the funnel table, and the page's "Period" row would
silently add two disjoint windows together and call the result a period. That
would be a worse lie than a table that is honestly dated.

**If the pixel funnel matters to this client, the refresh has to run at least once
every 28 days.** That is the only way to keep it.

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
`start_time`/`end_time`; **max lookback 28 days, hard.** Miss that window and the
days are unrecoverable — see "The store pixel has a 28-day wall" above. Events are stamped **−07:00**, and
an IST day D is the 24 buckets from (D−1) 12:00 through D 11:00. These counts
cover all site traffic, not only visitors from ads, so they run ahead of the Meta
lead count — the page says so.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
