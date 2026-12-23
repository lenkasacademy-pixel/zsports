# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 23 Dec 2026: the account is running again, and it is now mostly a
bat shop.** The spending limit that stopped everything in late September no longer
binds — delivery resumed on **1 October** and has continued, with gaps, ever since.
`STOP_REASON` is back to `null`. Lifetime spend on `1811409506889048` is
**₹83,783.07**, against ₹14,406.77 at the last snapshot: the account has spent
nearly six times as much again in the twelve weeks since.

**Five new campaigns have appeared, and all five sell the Air Light bat.** Together
they are now the account's main business:

| Product line | Spend | Result | Each |
|---|---|---|---|
| **Air Light** (4 campaigns) | **₹61,024.66** | 117 purchases | **₹521.58** |
| Z-Bat Clinic (2) | ₹10,135.73 | 10 sessions | ₹1,013.57 |
| AI Bat Fit Quiz (3) | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat (2) | ₹5,929.98 | 2 sales | ₹2,964.99 |

Air Light is **73% of everything the account has ever spent** and the only line that
has sold at any volume. `Air Light · Purchase (Copy)` is the single live campaign
(₹1,200/day) and was still delivering on the snapshot day. Its two best creatives,
`Air Light - Hook1` and `Air Light - Hook5`, have taken ₹16,818 and ₹10,417 for 42
and 22 purchases. There is now a fourth group in `GROUPS` — `air` — so the page
prices Air Light sales in their own currency rather than blending them with Dream
Bat's.

**The quiz is still dead and still unchanged.** No quiz campaign has spent since
21 September — **93 days** — and the three of them remain at exactly ₹6,692.70 and
1,019 leads, as they have at every refresh since. The quiz-only arrays (`DAILY`,
`REELS`, `PLACE`, `AGE`) carry no new figures; `DAILY` is only padded with zero rows
so its last row is still `SNAP_DAY`. The page works all of this out and says it in
its own words — do not hand-write a note about it.

**The quiz now describes 8% of the account.** When this report was built the quiz
was the whole story. It is now the smallest line on the account by spend, and the
account section above it is the part the client should be reading.

**Dream Bat still cannot sell.** Two campaigns, ₹5,929.98, **2 purchases** between
them, against 170 adds to cart and 41 site leads. The newer one (`Dream · No AI Bat
test`, ₹2,948.04) was an explicit test of the funnel without the quiz in front of
it and returned a single sale. The cart problem this report first flagged in
September is unchanged — and Air Light, running the same shop and the same cart,
converts fine, so it is the Dream Bat offer rather than the checkout.

**`Clinic · Parel ₹199 (Copy)` spent ₹837.52 on 2–3 November and returned
nothing** — no adds to cart, no site leads, no sale. It had never been switched on
before. The page names it automatically; the note is computed, not written.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** All eleven
campaigns on account `1811409506889048` are now first-class: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.

**Leads and purchases are never blended.** The account sells four different
things — quiz leads, ₹199 clinic sessions, Dream Bats and Air Light bats — so each
group is priced in its own currency and there is deliberately no single
account-wide "cost per result". `CAMPS_ALL[i][5]` says which result kind a
campaign reports, and `CAMPS_ALL[i][2]` which group it belongs to
(`quiz` / `clinic` / `dream` / `air`). **Adding a product line means adding one
entry to `GROUPS`** — nothing else; every count and total on the page is derived.

**No count of campaigns is written by hand any more.** The masthead, the account
intro and the account table's footer all read `CAMPS_ALL.length`, and the note
under the account table works out for itself which campaigns have a blank in the
result column and why. Before this refresh three of those said "six" and one had
been left mid-sentence by a campaign that changed state.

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

Two exceptions are expected and must be read, not suppressed:

- **The live campaign drifts against itself.** Campaign-level day rows and ad-level
  lifetime totals pulled minutes apart will not match on the campaign that is still
  running, because Meta is still settling the part-day. On the 23 Dec pull
  `Air Light · Purchase (Copy)` differed by ₹2.81 and 25 impressions, and the
  account's own figure for 23 Dec moved **₹32.65 between two calls** (₹244.23 →
  ₹276.88). This is what `SNAP_DAY` exists for; never let it set a headline.
- **Meta's own lifetime and daily totals can disagree on a conversion.**
  `Clinic · Parel ₹199 sessions` reports **11 purchases** at campaign level and at
  ad level, but its day rows sum to **10**, and no extra day exists to hold the
  eleventh (checked: the campaign has no rows at all after 12 Oct). Both numbers
  are Meta's. Carry them as pulled and flag the gap rather than forcing agreement.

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
`start_time`/`end_time`; **max lookback 28 days**. These counts cover all site
traffic, not only visitors from ads, so they run ahead of the Meta lead count —
the page says so.

**`PIXEL` is a rolling 28-day window, not the whole report period.** That is the
only table on the page that is not the full span, because the dataset API will not
serve older data. The page states the window it is showing, read off `PIXEL`'s own
first and last row. The September figures this array used to hold are in git
history, not on the page.

**Bucket by the instant, not by the printed offset.** The earlier note here said
events are stamped **−07:00** and an IST day D is the 24 buckets from (D−1) 12:00
through D 11:00. That was true in September — but the stamps are US Pacific local
time, which was −07:00 under daylight saving and is **−08:00** from November, so
the wall-clock rule silently shifts by an hour. The offset-proof form of the same
rule: parse each bucket's timestamp with its stated offset, then

    IST day = UTC date of (unix + 19800)

which puts the 24 buckets from (D−1) 19:00 UTC to D 18:00 UTC in IST day D —
exactly what the old −07:00 rule produced, and correct in either season.

`ClinicBookOpened`, `ClinicSlotPicked` and `Schedule` began firing on 12 Sep 2026
(the clinic booking flow) and are carried in `PIXEL`; the funnel note mentions
them automatically once they have volume.
