## Cursor Cloud specific instructions

This repository (`permarket-feed`) is a **data-only** repository containing a single `premarket.json` file with sample premarket stock ticker data. There are no application services, no package managers, no build systems, no tests, and no linting configurations.

### Working with the data

- `premarket.json` is a JSON array of objects with keys: `ticker`, `pre_pct`, `volume`, `avgVolume`.
- Validate JSON with `python3 -c "import json; json.load(open('premarket.json'))"` or `jq . premarket.json`.
- Both `python3` and `jq` are available in the environment for querying/filtering the data.

### No services to run

There are no dev servers, databases, or background services. The environment is ready as-is after cloning.
