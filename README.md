# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

Snapshot **6 December 2026, 8:10 am IST**, covering **8 Sep – 6 Dec 2026**.

## Status as of 6 Dec 2026: the limit was lifted and the account is a bat-sales account now

**The account spending limit that stopped everything on 26 Sep has been raised or
removed.** Delivery resumed on 1 October and the account has spent
**₹72,203.57** since 8 September — five times the ₹14,406.77 the last snapshot
reported. `STOP_REASON` is now `null`; the page works the stop note out from
`CAMPS_ALL` and `DAILY_ALL` and has cleared it on its own.

**The account went from 6 campaigns to 11**, and the new money is all on one
product, the **Air Light** bat:

| Campaign | Status | Spend | Purchases | Each |
|---|---|---|---|---|
| Air Light · Purchases | PAUSED | ₹21,613.12 | 31 | ₹697.20 |
| Air Light · Purchases (Copy) | **LIVE** | ₹18,723.89 | 45 | **₹416.09** |
| Air Light · Purchases (Copy 2) | PAUSED | ₹8,898.50 | 17 | ₹523.44 |
| Air Light · Bid cap test ₹340/₹320 | PAUSED | ₹209.65 | 2 | ₹104.83 |
| Dream Bat · No-quiz test | PAUSED | ₹2,948.04 | 1 | ₹2,948.04 |
| Clinic · Parel ₹199 (Copy) | PAUSED | ₹837.52 | 0 | — |

**Air Light is the whole account now**: ₹49,445.16 for **95 purchases at
₹520.48 each**, 68% of everything the account has ever spent. The live `Copy`
campaign is buying them at **₹416.09**, the best of the four, and is the only
campaign on the account still delivering.

**The ₹199 clinic is the line to question.** It has now spent ₹10,135.73 across
its two campaigns for **11 sessions — ₹921.43 of advertising to sell a ₹199
session**. Nine of those came from one ad (`Clinic ₹199 · Video 4 · Copy 3 Local
offer`); the nine new `Reel … v2` creatives added in October produced two
between them on ₹2,559 of spend. The clinic stopped on 12 Oct and the Copy ran
two days in November for ₹837.52 and **no sale at all**.

**Dream Bat still cannot sell a bat.** ₹5,929.98 across its two campaigns for
**2 purchases** — the cart problem the quiz funnel had in September is still
there on campaigns that never touch the quiz. The `No-quiz test` was built to
check exactly that and came back with 1 purchase on ₹2,948.04 and 17 site leads.

**The bid cap test is the one genuinely cheap thing on the account** — ₹209.65
for 2 purchases at ₹104.83 — but it ran three days and spent almost nothing, so
it is a signal, not a result. It is worth re-running at a budget that can prove
it.

## The quiz has been dark for 76 days

**All three quiz campaigns read PAUSED and none has spent since 21 September.**
Nine refreshes now at exactly ₹6,692.70 and 1,019 leads, with not even a
late-attributed lead moving. `DAILY` still runs to `SNAP_DAY`, so the page
counts the dark days itself and says how many; do not hand-write that number.

The quiz keeps its own sections below the account view, because it is still the
only funnel on the account with site events behind it. `DAILY`, `REELS`,
`PLACE`, `AGE`, `H` and `PLACE_DRIFT` are **unchanged this refresh** — the three
campaigns' lifetime figures came back identical to the paisa, which is the check
that let them stand.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All
campaigns on account `1811409506889048` are first-class: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive the
account section at the top, and every campaign gets its own creative table.

**Leads and purchases are never blended.** The account sells four different
things now — quiz leads, ₹199 clinic sessions, Dream bats and Air Light bats —
so each group is priced in its own currency and there is deliberately no single
account-wide "cost per result". `CAMPS_ALL[i][5]` says which result kind a
campaign reports and `CAMPS_ALL[i][2]` which group it belongs to. **Air Light
was added as a fourth group this refresh**; a new product needs a new group, not
a line in an existing one.

**Reach is carried, not derived.** `CAMPS_ALL[i][6]` is Meta's own
de-duplicated lifetime reach per campaign. It can never be obtained by adding
the day rows up, so the account table shows it per campaign and leaves the total
blank.

**The page detects a delivery stop on its own**, computed from `CAMPS_ALL`
status and `DAILY_ALL`, so it clears itself when delivery resumes — which is
exactly what happened this refresh. Do not hand-write or hand-remove that note.

**What the builder asserts before writing the file:** for every campaign, its
day rows and its ad rows must agree on spend, impressions, link clicks, page
views, adds to cart, purchases and leads; the three quiz campaigns in
`DAILY_ALL` must reconcile against the quiz-only `DAILY` on spend, impressions,
page views, cart adds and leads; and every day's campaign rows must sum to
Meta's own `level: "ad_account"` daily total on spend **and** impressions. Reach
is excluded from these checks on purpose. All of it passed this refresh, with
one exception that is in the next section.

## Traps this refresh hit

### `clicks` is not the column — `link_click` is

`DAILY_ALL[5]` and `ADS_ALL[6]` are **link clicks**, not the `clicks` field.
Pulling `clicks` gives a larger number (all clicks, including profile taps and
reactions) and it will not match what is already published: 13 Sep on the clinic
is 66 link clicks and 92 clicks. Ask for `link_click` by name.

### A settled day can still gain a result

25 September on the clinic was published as ₹13.29 / 1 click / **0 purchases**.
It now reads **1 purchase** — attributed ten weeks after the fact. Nothing else
on the day moved. This was caught only by the day-rows-against-campaign-lifetime
check, which came out one purchase short; the arithmetic is the only thing that
finds it, because no status, name or spend changed. **Re-pull the whole history,
not just the recent days.**

### The 200-row cap

Meta returns a row per campaign per day and silently drops entities once the
response runs past ~200 rows. Eight non-quiz campaigns over 90 days is 720
campaign-days, so the pull was chunked into four windows of ~22 days each and
every chunk reconciled against the account daily total before it was trusted.
Same lesson as `halcyon-reports`.

### Archived entities drop out of an unfiltered read

One campaign and nine ads are archived on this account. Pass
`effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED","CAMPAIGN_PAUSED", …]`
on both the campaign and the ad pull. None of the archived ads had spend this
time, so nothing was lost — but that was luck, not design, and
`elixir-reports` lost ₹65,551 to exactly this.

### One campaign is deliberately not in the report

`OLD · DO NOT USE · Z-Bat Clinic Leads (replaced by ₹199 Session Sales)`
(`120252806446910067`) is ARCHIVED and has **never delivered** — Meta returns no
spend, impression or result fields for it at all. It is left out of `CAMPS_ALL`.
Add it the day it spends, **appended to the end** so no historical row
re-labels itself.

### The part-day really does move

6 December read **₹379.39 / 2,146 impressions** on one campaign pull and
**₹381.12 / 2,168** on another a few minutes later. The later figure is in the
file and matches both the account-level and the ad-level read. `ACCOUNT_SPEND`
is the sum of `DAILY_ALL`, ₹72,203.57; Meta's own account lifetime read moments
afterwards was ₹72,205.78, ₹2.21 further on. That gap is the live day, not an
error — and it is the reason `SNAP_DAY` is held out of every headline.

## Shape

`index.html` is a **single self-contained file**. Figures live in flat arrays in
the `<script>` block at the bottom; everything above them — every table, every
bar, **and every sentence** — is rendered from those arrays at load time. Nothing
calls the network. There is no build step and no separate internal version.

This is the same shape as the Elixir Creative Ledger and the O2 / Halcyon calls
reports, and it is what makes the page safe to refresh automatically: no prose
goes stale when a day is added, because no prose is written by hand.

**Four phrases used to be hand-counted and are not any more**: the campaign
count in the masthead and in the account intro, the "All six" label on the
campaign table's total row, and the sentence explaining which result cells are
blank. All four now read off `CAMPS_ALL` and `DAILY_ALL`. If you find another
hand-typed number in the markup or the script, make it derived rather than
updating it.

## Refreshing it

Patch the arrays, nothing else:

| Array | Row shape |
|---|---|
| `DAILY` | `[date, spend, impressions, lpv, cart adds, leads]`, one per day, quiz only |
| `REELS` | `[creative, spend, impressions, lpv, cart adds, leads, [campaign indexes]]`, sorted by spend desc |
| `PLACE` | `[platform, position, spend, impressions, lpv, leads]` |
| `AGE` | `[band, gender, spend, impressions, lpv, leads]` |
| `PIXEL` | `[date, ...counts in EV order]` — `EV` names the events |
| `CAMPS_ALL` | `[id, label, group, status, daily budget, result kind, reach]` |
| `DAILY_ALL` | `[campaign index, date, spend, impressions, reach, link clicks, lpv, cart adds, purchases, leads]` |
| `ADS_ALL` | `[name, campaign index, status, spend, impressions, reach, link clicks, lpv, cart adds, purchases, leads]` |
| `SNAP_DAY` | the still-running day; `SNAP_TS` the snapshot stamp |

**`CAMPS_ALL` is index-stable. Append only** — `DAILY_ALL[0]` and `ADS_ALL[1]`
point into it, and reordering silently re-labels history. The five campaigns
added this refresh went on the end as indexes 6–10, in order of first delivery.

**The last `DAILY` row must be `SNAP_DAY`.** The page treats that day as still
accruing: it is shown separately, labelled "so far", and excluded from every
headline total and from the blended cost per lead. That is the guard against
Meta's ~48h revisions — a part-day must never set a headline number. It holds
even when the quiz is dark: `DAILY` carries a zero row for every day from the
last spending day to `SNAP_DAY`, which is how the page knows it has been dark
for 76 days rather than for 9.

`ALL_DAYS` is the account-wide day axis and must span the same range.

### Checks that must pass before publishing

- `REELS` totals equal `DAILY` totals on spend, impressions **and** leads.
- `AGE` totals equal `DAILY` totals on spend and leads.
- `PLACE` matches `DAILY` exactly on leads; a few rupees of spend drift is
  Meta's own breakdown rounding and is reported on the page (`PLACE_DRIFT`).
- Every campaign's `DAILY_ALL` rows equal its `ADS_ALL` rows on spend,
  impressions, link clicks, page views, cart adds, purchases and leads.
- Every day's `DAILY_ALL` rows sum to the `level: "ad_account"` daily total on
  spend and impressions. The only day allowed to differ is `SNAP_DAY`.

### Store pixel

Pull with `ads_get_dataset_stats`, `aggregation: "event"`, unix
`start_time`/`end_time`; **max lookback 28 days**. These counts cover all site
traffic, not only visitors from ads, so they run ahead of the Meta lead count —
the page says so.

**`PIXEL` could not be extended this refresh and will never be fillable for the
gap.** It still covers 8–29 Sep, the days the quiz itself ran. 30 Sep – 8 Nov is
now older than the 28-day lookback, so those site events are gone for good; the
page states its own window and the reason rather than letting a two-month-old
block pass as current. Nothing was stretched over the hole: a "Period" total
across a 40-day gap would be a number that means nothing.

**Check the UTC offset before bucketing.** The old recipe — "events are stamped
−07:00, and an IST day D is the 24 buckets from (D−1) 12:00 through D 11:00" —
was right for September and is **wrong from 1 November 2026**, when US daylight
saving ended and the stamps moved to −08:00. The offset is in the response; read
it rather than assuming it, or every bucket lands an hour out.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
