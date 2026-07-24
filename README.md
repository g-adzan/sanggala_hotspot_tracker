# Fire Hotspot Dashboard

A single-page dashboard showing VIIRS hotspot detections inside the project boundary,
compared against the three previous years. Built for management and the field team.

Text on the page is in Indonesian. There is no build step and no server: the page is one
HTML file that reads its data directly from a published Google Sheet.

## Live page

Published through GitHub Pages. See **Settings > Pages** for the address.

## What it shows

- Status line: Normal, Waspada, or Awas, based on where the current year sits against the baseline.
- Four figures: detections this season, last 30 days, last 7 days, and the baseline median for today.
- Cumulative chart: current season against the baseline median and range. Hover or tap for daily values.
- Daily chart: detections per day across the fire season, 1 June to 30 September, shown against
  the baseline mean for the same calendar date. Saturdays and Sundays are ticked below the axis,
  and a marker shows where current-year data ends.

## Data source

The page reads a CSV published from the `Feed_Dashboard` tab of the
**Data Storage - Fire Event** spreadsheet.

That tab is a QUERY over `Sheet1` returning five columns only:

    Tanggal, Jam, satellite, Blok, Ket

Owner names, village names, and coordinates are deliberately excluded, because publishing a
sheet makes it readable by anyone holding the link.

To publish: File > Share > Publish to web > select `Feed_Dashboard` > CSV.
The URL must contain `gid=`, `single=true`, and `output=csv`.

## Configuration

All settings sit near the top of the `<script>` block in `index.html`.

| Setting | Purpose |
| --- | --- |
| `SUMBER_CSV` | Address of the published CSV. Empty means the page falls back to embedded data. |
| `BLOK_DIPAKAI` | Blocks included in every figure. Currently Blok 1 and Blok 2. Other rows are ignored. |
| `JUMLAH_TAHUN_DASAR` | Size of the baseline window, counted back from the current year. Set to 3. |
| `MUSIM_MULAI`, `MUSIM_AKHIR` | Season window as `[month, day]`, month counted from 0. Set to 1 June and 30 September. Both charts, the status line, and the season figure all use it. |

## How updates flow

New rows in `Sheet1` reach the page automatically. Google caches the published CSV for about
five minutes. The page fetches fresh data each time it loads, so a screen left open overnight
will show stale figures until refreshed. To auto-refresh, add this before the final `mulai();`:

```javascript
setInterval(mulai, 15 * 60 * 1000);
```

## Notes and limits

- Figures count **satellite detections, not distinct fires**. One fire seen by two satellites on
  the same day counts twice.
- Every figure counts detections inside the season window only. Detections outside 1 June to
  30 September are excluded, so the season figure is lower than the calendar-year total.
- The peak here is July and August. Figures read before August cover only the start of the season.
- Dates must be in `YYYY-MM-DD` form. Other formats are rejected and the page shows an error
  rather than silently reporting zero.
- With a three-year baseline, the shaded range is close to the plain minimum and maximum of those
  years. Read it as a rough guide, not a statistical interval.
- The grey bars on the daily chart are a mean over three years for one exact calendar date, so
  they are noisy. Compare the general level, not single days.
- Every detection still needs ground checking. Satellites can flag hot bare ground and can miss
  small fires under canopy.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The dashboard. Self-contained, including a fallback copy of the data. |
| `README.md` | This file. |
