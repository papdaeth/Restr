# ORB - NY Session (Multi-Day)

A TradingView Pine Script v5 indicator implementing an Opening Range Breakout
(ORB) workflow: a 15-minute NY session range (default 09:15-09:30 America/New_York),
recreated automatically every trading day, with a rolling history kept on the
chart and alerts for touches, rejections, and breaks of each level.

## File

- `ORB_NY_Session.pine` — paste into TradingView's Pine Editor and add to chart.

## What it does

- **Automatic daily ORB**: builds the High/Low of the configured session window
  (default `0915-0930` New York time, Mon-Fri) and finalizes it the moment the
  window closes.
- **ORB Mid**: plotted as `(High + Low) / 2`.
- **Three levels per day**:
  - ORB High — green
  - ORB Mid — yellow
  - ORB Low — red
- **Rolling history**: keeps the last *N* trading days of ORBs on the chart
  (default 25, configurable 1-100). Older ones are deleted automatically once
  the limit is exceeded.
- **Fade older ORBs**: to keep the chart readable with many days on screen,
  older ORB lines/labels progressively fade toward the background while the
  current day's ORB stays fully opaque (toggle "Fade Older ORBs", tune with
  "Max Fade of Oldest ORB").
- **Fresh vs. unfresh ORBs**: an ORB is "fresh" for a chosen number of trading
  days after it forms (default 5), then becomes "unfresh" — still kept on the
  chart per the history setting above, but no longer checked for touches.
  Line extension is controlled separately for each state:
  - "Extend Fresh ORB Lines" (default **on**) — fresh levels keep growing
    bar-by-bar to the current time, so they stay visible for later retests.
  - "Extend Unfresh (Expired) ORB Lines" (default **off**) — once an ORB goes
    unfresh, its line stops growing and stays fixed at whatever length it had
    reached, instead of continuing to stretch across the whole chart.
- **Alerts** via `alert()` calls, matching this phrasing:
  - `Price touched Tuesday ORB Mid.`
  - `Price rejected Monday ORB High.`
  - `Price broke below Wednesday ORB Low.`

  Each level fires "touched" whenever price newly makes contact with it
  (not just the first time — a level can be touched again on a later-day
  retest), then either "rejected" (price closed back on the side it came
  from) or "broke above/below" (price closed through to the other side),
  based on that bar's close. After a break, the reference side flips so the
  next contact is judged against the new side.

## Setup on TradingView

1. Open Pine Editor → New blank indicator → paste the contents of
   `ORB_NY_Session.pine` → Add to Chart.
2. Use a **1-5 minute chart** for building the range — the script needs bars
   that align with the session window to compute an accurate high/low. Higher
   timeframes (30min+) may not capture the window correctly.
3. To get notified: click the chart's Alert (clock) icon → Condition → select
   this indicator → choose **"Any alert() function call"** → set expiration /
   notification method → Create.
4. Use the indicator's inputs to toggle which alert types (touch / rejection /
   break) fire, adjust colors, line width, history length, and how many days
   each level's line keeps extending.

## Inputs

| Group    | Input                                   | Default            |
|----------|------------------------------------------|--------------------|
| Session  | Session window                            | `0915-0930:23456`  |
| Session  | Timezone                                   | `America/New_York` |
| History  | Number of past ORB days to keep            | 25                 |
| History  | Fresh window (trading days)                | 5                  |
| History  | Extend fresh ORB lines                     | on                  |
| History  | Extend unfresh (expired) ORB lines         | off                 |
| Levels   | Show/hide High, Mid, Low + colors, width   | all on, green/yellow/red |
| Levels   | Show day labels                            | off                 |
| Levels   | Fade older ORBs / max fade %               | on, 85%             |
| Alerts   | Enable touch / rejection / break alerts    | all on             |

---

# Smart Money Concepts + Pivot Points [Merged]

A single TradingView Pine Script v6 indicator that combines LuxAlgo's
"Smart Money Concepts" (market structure, order blocks, fair value gaps,
equal highs/lows, premium/discount zones, MTF highs & lows) with
TradingView's built-in "Pivot Points Standard" (Traditional / Fibonacci /
Woodie / Classic / DM / Camarilla pivots), so both run as one indicator
instead of two.

## File

- `SMC_Pivot_Merged.pine` — paste into TradingView's Pine Editor and add to
  chart.

## What it does

- All Smart Money Concepts features from the original LuxAlgo script:
  internal & swing market structure (BOS/CHoCH), internal & swing order
  blocks, fair value gaps, equal highs/lows, strong/weak high-low swing
  points, premium/discount/equilibrium zones, and MTF daily/weekly/monthly
  highs & lows.
- All Pivot Points Standard features from TradingView's built-in script:
  selectable pivot type (Traditional, Fibonacci, Woodie, Classic, DM,
  Camarilla), selectable anchor timeframe (Auto through Decennially),
  daily-based vs. intraday calculation, and configurable label/line display
  per level (P, S1-S5, R1-R5).
- Settings are grouped separately in the indicator's inputs panel: the
  Smart Money Concepts groups keep their original names (e.g. "Smart Money
  Concepts", "Order Blocks", "Fair Value Gaps"), while the Pivot Points
  groups are prefixed "Pivot Points" / "Pivot Points - Labels" / "Pivot
  Points - Levels" so the two feature sets don't get mixed together.

## Notes

- Licensing: the Smart Money Concepts portion is derived from LuxAlgo's
  script (CC BY-NC-SA 4.0 — non-commercial use only, share-alike). The
  Pivot Points Standard portion is adapted from TradingView's built-in
  script.
- Requires Pine Script **v6** (the Pivot Points Standard portion relies on
  v6-only built-ins: `ta.pivot_point_levels()`, `time_tradingday`, and
  `matrix<UDT>` support). Verify the script compiles without errors in the
  Pine Editor before relying on it, since TradingView's compiler is the
  final source of truth for Pine syntax.
- Both feature sets already cap their own drawings at Pine's per-script
  maximums, so `max_lines_count`, `max_labels_count`, and `max_boxes_count`
  are all set to 500 (the hard cap) in the merged `indicator()` call.
