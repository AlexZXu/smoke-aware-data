# smoke-aware-data

Hourly PM2.5, smoke, fires and weather for [Smoke Aware](https://github.com/AlexZXu/smoke-aware), as JSON files.

The files are on the [`data` branch](https://github.com/AlexZXu/smoke-aware-data/tree/data), not this one. This branch only holds the job that updates them.

## Layout

    days/YYYY/YYYY-MM-DD.json    one day, every monitor that reported
    smoke/YYYY/YYYY-MM-DD.json   smoke outlines, fire detections and large incidents, from 2018
    conditions/YYYY/YYYY-MM-DD.json   weather, fires, normal PM2.5 and smoke label at each monitor, from 2018
    history/ID.json              every day of one monitor from 2018 to 2025
    history-now/ID.json          the same from 2026 on
    monitors.json                every monitor since 2018, with its first and last day
    timeline.json                per day since 2010: monitors reporting, how many were unhealthy, smoke days
    index.json                   latest date, time of the last update, which feeds responded

A day file looks like this:

    {
      "date": "2026-12-17",
      "updated": "2026-12-19T03:17Z",
      "sources": [{"name": "airnow", "ok": true}, ...],
      "monitors": [
        {"id": "...", "name": "Weaverville", "state": "CA", "country": "US",
         "latitude": 40.7347, "longitude": -122.9411, "timezone": "America/Los_Angeles",
         "feed": "airnow", "temporary": false,
         "mean": 43.7, "max": 90.0, "min": 13.0, "hours": 24,
         "hourly": [32.0, 33.0, ...]}
      ]
    }

- Values are PM2.5 in µg/m³. `hourly` has 24 entries, `null` where nothing was reported.
- A day runs midnight to midnight in the monitor's local standard time, so every day has 24 hours.
- Monitors are sorted by daily mean, highest first.
- Readings below -10 are treated as instrument faults and dropped. Values from -10 to 0 are set to 0.

To read one file directly:

    https://raw.githubusercontent.com/AlexZXu/smoke-aware-data/data/days/2026/2026-12-17.json

## Source

All readings come from the public monitoring exports of the US Forest Service [AirFire](https://www.airfire.org/) group, which combine three feeds:

| Feed | What it is | From |
|---|---|---|
| `airnow` | Permanent monitors reported to EPA's AirNow | 2014 |
| `wrcc` | Temporary monitors placed near fires | 2010 |
| `airsis` | Temporary monitors placed near fires | 2014 |

Where a location is in two feeds, one copy is kept, in the order above. Days from 2010 to 2013 hold only a handful of WRCC monitors.

AirNow data is preliminary and has not been through EPA's validation. High PM2.5 is not always wildfire smoke.

## Updates

A GitHub Actions job is scheduled every three hours, with extra runs from 12:37 to 14:37 UTC, and rebuilds the last four days of `days/` and `smoke/`, because readings arrive late. The first run after 12:00 UTC also brings `conditions/`, `history-now/`, `monitors.json` and `timeline.json` up to yesterday. The `data` branch is always a single commit that the job replaces, so its history does not grow. The code is in [`pipeline/`](https://github.com/AlexZXu/smoke-aware/tree/main/pipeline) of the site's repo.
