# Fire Hotspot Dashboard

A single-page dashboard showing VIIRS hotspot detections inside the project boundary,
compared against the three previous years. Built for management and the field team.

Text on the page is in Indonesian. There is no build step and no server: the page is one
HTML file that reads its data directly from a published Google Sheet.

## Live page

Published through GitHub Pages. See **Settings > Pages** for the address.

## What it shows

- Status line: Normal, Waspada, or Awas, based on where the current year sits against the baseline.
- Four figures: detections this year, last 30 days, last 7 days, and the baseline median for today.
- Cumulative chart: current year against the baseline median and range. Hover or tap for daily values.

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
- The fire season here runs July to August. Figures before August cover only the start of the year.
- Dates must be in `YYYY-MM-DD` form. Other formats are rejected and the page shows an error
  rather than silently reporting zero.
- With a three-year baseline, the shaded range is close to the plain minimum and maximum of those
  years. Read it as a rough guide, not a statistical interval.
- Every detection still needs ground checking. Satellites can flag hot bare ground and can miss
  small fires under canopy.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The dashboard. Self-contained, including a fallback copy of the data. |
| `README.md` | This file. |
