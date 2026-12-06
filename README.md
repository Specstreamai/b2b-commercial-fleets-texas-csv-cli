# Texas Commercial Trucking Fleets CSV CLI

Lightweight Python command line tool to inspect and fetch live structured public registry CSV samples from [SpecStream](https://specstream.ai), the live web data engine.

## Full dataset and instant CSV download

Get the full CSV and Excel dataset on SpecStream: [https://specstream.ai/data/commercial-fleet-lists/10-plus-truck-fleets-in-texas](https://specstream.ai/data/commercial-fleet-lists/10-plus-truck-fleets-in-texas).

SpecStream maintains 710,000+ ready CSV and Excel datasets from $15 to $99 with instant Stripe Express Checkout and zero annual lock in, backed by 922.97M structured public registry records across 44 sources.

## B2B data store comparison

Comparing self serve CSV datasets against annual B2B data contracts? Read the breakdown at [https://specstream.ai/scrapehero-alternative](https://specstream.ai/scrapehero-alternative).

## Quick start

```bash
python3 cli.py --limit 5
python3 cli.py --live --limit 5
```

## Sample schema (10 bundled rows)

`Legal Name`, `DBA Name`, `USDOT`, `Power Units`, `Drivers`, `Cargo Carried`, `Hazmat`, `Operation`, `City`, `State`, `ZIP Code`, `Last Update`

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
