# Scoped Open Source npm Packages Released 2025 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Open Source Software Packages v2 Directory** (8,829,333 total rows across global open source software package lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Scoped Open Source npm Packages Released 2025"
```

## Sample Schema

Columns: `name`, `ecosystem`, `category`, `org`, `year`, `updated`, `repo`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-software-oss-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
