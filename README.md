# MuseumPlus Person Alias Updater

This script updates Person records in MuseumPlus via the RIA-WS API:

1. The main name (e.g. `PerOrganisationMainBodyTxt`) is changed to a new value.
2. The previous main name is stored as an alias in `PerNameOtherGrp`, with a
   configurable name type (e.g. "Alias").

It is designed to be idempotent (optional check) and safe to run in batches.

## Requirements

- Python 3.9+
- Access to:
  - A PostgreSQL database containing the source data for name changes
  - A MuseumPlus RIA-WS endpoint

Install dependencies:

```bash
pip install -r requirements.txt
