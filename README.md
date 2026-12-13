# zsports

Client-facing Meta ads reports for **Shah Sports Tech Private Limited** (Z-Bat).

| Report | Period | Live |
|---|---|---|
| Z-Bat — every Meta campaign | from 8 Sep 2026, rolling | [index.html](https://lenkasacademy-pixel.github.io/zsports/) |

Source: Meta Ads API, ad account `1811409506889048` (zbats), plus store pixel
dataset `1380826504029254`. Figures are in the advertiser's time zone, currency INR.

**Status as of 13 Dec 2026: the account is fully paused, and it has moved on to a
different product.** Every one of the 12 campaigns reads PAUSED or ARCHIVED at Meta.
The last day with any delivery was **9 Dec** (₹1,199.93); nothing has served in the
four days since. This is a decision, not a stop — the September
`account_spend_limit_reached` problem is over, delivery resumed on 1 Oct, and
`STOP_REASON` is back to `null`. The page works the pause out for itself from
`CAMPS_ALL` statuses and `DAILY_ALL`; do not hand-write or hand-remove that note.

**The account now spends on Air Light, not on the quiz.** Lifetime account spend is
**₹77,605.98**, up from ₹14,406.77 at the last snapshot. Four **Air Light** purchase
campaigns, all new since 14 Oct, account for **₹54,847.57 of it — 71% — and 103
purchases at ₹532.50 each**. That is now by far the most important thing on the
account, and the report describes it only through the account section; it has no
funnel sections of its own.

| Product line | Spend | Result | Each |
|---|---|---|---|
| Air Light (4 campaigns) | ₹54,847.57 | 103 purchases | **₹532.50** |
| Z-Bat Clinic (3 campaigns) | ₹10,135.73 | 11 sessions | ₹921.43 |
| AI Bat Fit Quiz (3 campaigns) | ₹6,692.70 | 1,019 leads | ₹6.57 |
| Dream Bat (2 campaigns) | ₹5,929.98 | 2 sales | ₹2,964.99 |

**The quiz has not moved by a single paisa since 21 September.** Still exactly
₹6,692.70 and 1,019 leads — now across **83 dark days**, not three. Every quiz
figure on the page is byte-identical to the last snapshot: `REELS`, `PLACE`, `AGE`
and the `DAILY` rows through 21 Sep were all re-pulled and all matched, so nothing
was re-attributed. Only the zero rows extending `DAILY` to `SNAP_DAY` are new.
They also read PAUSED on 20 and 21 September *while spending*, so do not assume a
PAUSED status means a campaign is finished — always re-pull the days.

**Dream Bat finally sold one.** `Dream Bat · Direct sales` is at ₹2,981.94 over
8 days and has **1 purchase** (it had none at the last snapshot, after ₹1,337.01).
A second campaign, `Dream · No AI Bat Test` — the same product sold without the
quiz — spent ₹2,948.04 for **1 purchase and 17 site leads**. Between them the Dream
Bat line is ₹5,929.98 for 2 sales. The old cart problem is still the story: 170
adds to cart across the two campaigns, two sales out of them.

**The clinic gained a late-attributed purchase in September.** 25 Sep moved from 0
to 1 purchase after publication — the only September revision in the whole account.
The clinic closed at ₹9,298.21 for **11 sessions** (₹921.43 each) over 15 days,
13 Sep–12 Oct. Its copy, `Clinic · Parel ₹199 (Copy)`, ran two days in November for
₹837.52 and **no sale at all**.

**One campaign is in `CAMPS_ALL` with no data on purpose.**
`OLD · DO NOT USE · Z-Bat Clinic Leads` (`120252806446910067`) is ARCHIVED and has
never delivered — Meta returns no metric fields for it. It is carried as a
never-delivered row so the page's "every campaign on this account" claim is true;
the table renders it as *never delivered* and the note explains the blank.

**The store pixel window could not be extended.** `PIXEL` still covers
**8–29 Sep only**. `ads_get_dataset_stats` serves at most the last 28 days, so
30 Sep – 15 Nov can no longer be fetched by any means, and the days that *are*
fetchable are Air Light store traffic rather than quiz-funnel traffic. Leaving it
is the honest option: the quiz funnel it documents stopped on 21 Sep. The page now
prints the pixel window's own date range and says why it stops short, so it cannot
be mistaken for the whole report period. **If the quiz is ever restarted, pull the
pixel daily from that day on** — the window closes 28 days behind.

## Every campaign is tracked (changed 25 Sep 2026)

The report used to cover the three quiz campaigns only, with the clinic and Dream
Bat reduced to a footnote in an `OTHER` list. **That list is gone.** Every campaign
on account `1811409506889048` is now first-class — 12 of them as of 13 Dec: `CAMPS_ALL`,
`DAILY_ALL` (a row per campaign per day) and `ADS_ALL` (a row per ad) drive a new
account section at the top, and every campaign gets its own creative table.

**Leads and purchases are never blended.** The account sells four different
things — quiz leads, ₹199 clinic sessions, Dream Bats and Air Light bats — so each
group is priced in its own currency and there is deliberately no single
account-wide "cost per result". `CAMPS_ALL[i][5]` says which result kind a campaign
reports and `CAMPS_ALL[i][2]` which product group it belongs to. The groups are
declared in `GROUPS` in `index.html`; **a new product line needs a new entry there**,
or its campaigns fall out of the tiles. `airlight` was added on 13 Dec for exactly
that reason. `Dream · No AI Bat Test` is filed under `dream` because it sells the
same bat, just without the quiz in front of it.

**Append new campaigns to the end of `CAMPS_ALL`.** `DAILY_ALL[i][0]` and
`ADS_ALL[a][1]` are indexes into it, so reordering re-labels history.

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

**It now also handles the case where nothing is ACTIVE at all.** That used to
render an empty string, so a fully paused account said nothing. It now says every
campaign is paused, names the last day with delivery and what it took, and counts
the days since — all read off `ALL_DAYS` and `DAILY_ALL`. A pause is reported as a
decision, not as a delivery or billing fault; those words are reserved for the
ACTIVE-but-not-serving case.

### Sentences that were not actually data-driven (fixed 13 Dec 2026)

The page's promise is that every sentence is rendered from the arrays. Four places
quietly broke that, and all four were wrong the moment the account grew past six
campaigns. They are now derived; **do not reintroduce a literal count or a
hard-coded `CAMPS_ALL[n]` index**:

- the masthead said `6 campaigns` — now `CAMPS_ALL.length`, and `still running`
  only when something is ACTIVE;
- the account intro opened `Six campaigns have run on this account`;
- the campaign table's total row read `All six`;
- the note under that table pinned `CAMPS_ALL[4]` and `CAMPS_ALL[5]` by index and
  asserted Dream Bat had **not one sale yet** — which stopped being true when it
  made one. It now finds the never-delivered and no-result campaigns in the data.

The headline Spend tile also said `N full days`, which read as 96 over a window
where only 11 days delivered; it now names the delivering days and the settled
days separately (`SPDAYS`). The status chip prints the real status for anything
that is neither ACTIVE nor PAUSED, so the ARCHIVED campaign no longer reads
`paused`.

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

**The 28-day limit is a one-way door.** `PIXEL` stops at 29 Sep 2026 and cannot be
extended backwards — 30 Sep onwards is past the lookback and is gone for good. The
page prints the pixel window's own first and last day and, whenever that last day
is earlier than `SNAP_DAY`, explains why it stops short. Do **not** paper over the
gap by appending the last 28 days to the September rows: the quiz has served
nothing since 21 Sep, so recent store traffic belongs to the Air Light campaigns
and would be attributed to a funnel that is not running.
