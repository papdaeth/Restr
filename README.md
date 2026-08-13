# ORB - NY Session (Multi-Day)

A TradingView Pine Script v5 indicator implementing an Opening Range Breakout
(ORB) workflow: a 15-minute NY session range (default 09:15-09:30 America/New_York),
recreated automatically every trading day, with a rolling history kept on the
chart and alerts for touches, rejections, and breaks of each level.

## Combined indicator: NY ORB + Asian Range + Volume

- `NY_ORB_Asian_Range_Volume.pine` — a single indicator merging three tools,
  each with its own on/off toggle so any combination can be shown:
  - **NY ORB** — same multi-day High/Mid/Low/history/alert logic as
    `ORB_NY_Session.pine` below.
  - **Asian Range** — the same range-tracking approach (multi-day history,
    fresh/unfresh fade + extend) applied to a configurable Asian session
    window (default `1900-0000`, `UTC-4`). This is a from-scratch
    reimplementation, not a copy of any specific third-party "Asian Range"
    script — no source for that script was available to merge directly.
  - **Volume** — a standard volume histogram (green/red by candle direction)
    with an optional moving-average line.

  The script is declared as a separate-pane indicator so the Volume histogram
  gets its own pane, while the ORB and Asian Range lines/labels are forced
  onto the main price chart (`force_overlay=true`).

## File

- `ORB_NY_Session.pine` — paste into TradingView's Pine Editor and add to chart.
- `NY_ORB_Asian_Range_Volume.pine` — the combined indicator described above.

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
