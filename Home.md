# pepystats

Lightweight Python client and CLI for pepy.tech download statistics. Daily output zero-fills missing dates; weekly/monthly/yearly rollups are available.

## What you get
- **overall** — a single number: total downloads over a window
- **detailed** — day-by-day (or resampled) totals across all versions, with zeros for gaps
- **versions** — per-version series you choose to track
- **Output helpers** - plain text, Markdown table, or CSV
- **Optional CLI plotting** - (matplotlib)

## Install

```bash
$ pip install pepystats
```

Requires Python 3.8+.

## Quickstart (CLI)

```bash
$ pepystats --help
$ pepystats overall chunkwrap --months 1 # one integer
$ pepystats detailed chunkwrap --months 1 --fmt md # Markdown table
$ pepystats detailed chunkwrap --months 3 --granularity weekly --fmt csv
$ pepystats versions chunkwrap --versions 2.4.1 2.4.0 --months 2 --fmt md
```

Tip: add `--plot` to detailed or versions to show a quick chart (needs a display).

## Common flags
project PyPI name (e.g. chunkwrap)
--months INT lookback window; 0 disables trimming (default 3)
--granularity daily | weekly | monthly | yearly (for detailed/versions)
--fmt plain | md | csv (default plain)
--api-key KEY pepy API key (or set PEPY_API_KEY)
--no-ci kept for parity; ignored with public v2 data

## Quickstart (Python)

```python
import pepystats as ps
total = ps.get_overall("chunkwrap", months=3)
df = ps.get_detailed("chunkwrap", months=1, granularity="daily")
dv = ps.get_versions("chunkwrap", versions=["2.4.1", "2.4.0"], months=2)
print(ps.to_markdown(df))
csv_text = ps.to_csv(dv)
```

### How the dates and buckets work
- All dates are interpreted as UTC and rendered YYYY-MM-DD.
- detailed (daily) fills every date between min and max (after any month trimming) with zeros where the API had no row.
- Weekly buckets end on Saturday (W-SAT).
- Monthly buckets start on the 1st (MS).
- Yearly buckets start on Jan 1 (YS).
- overall is simply the sum of downloads in the selected window.

### Authentication and rate limits
If pepy requires a key for your usage, set it like this:
```bash
$ export PEPY_API_KEY=YOUR_KEY
```

(You can also pass --api-key on the CLI.)

### Exit codes
0 success
1 error (e.g., HTTP 5xx or unauthorized)

### Troubleshooting
- “Unauthorized (401)”: provide an API key.
- “no data”: your lookback window may have trimmed everything; try --months 0.
- Plotting errors: on headless systems, run without --plot.

### Design notes and expectations
- Numbers from pepy, PyPI, or other mirrors can differ; treat them as directional rather than audit-grade.
- Resampling is client-side; if you rely on calendar alignment, verify the bucket rules above.
- The tool favors simple, reproducible tables over heavy visualization; bring your own plotting if you need more.

### Roadmap ideas (open to PRs)
- Cumulative views (running totals)
- Rolling averages and smoothing
- Export to Parquet/JSON
- Better error messages and retries

### Contributing
Issues and PRs are welcome on GitHub. Please include a minimal repro for any bug, and tests where feasible.

### License and attribution
See LICENSE in the repository for terms. Not affiliated with pepy.tech.
