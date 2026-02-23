# Energy Scenarios Spreadsheet Extraction Tool for PowerBI

**Date:** 2026-02-23
**Status:** Implemented
**Repository:** claremilford/Projects (`energy-scenarios/`)

---

## Executive Summary

A Python CLI tool that ingests energy scenario spreadsheets from major providers (IEA, BP, Shell, OPEC, ExxonMobil, S&P Global), normalises the data into a common model, handles unit conversion between energy units, and exports PowerBI-ready datasets.

**Problem:** Energy scenario data comes in wildly different formats — IEA uses wide tables with scenario+year column headers, BP publishes chart data packs with numbered sheets, Shell provides 5-year increment data across 100 regions, OPEC focuses on oil in mb/d, ExxonMobil uses Quads. Comparing scenarios across providers requires manual extraction and unit harmonisation.

**Solution:** A parser-per-provider architecture with a common data model (`EnergyRecord`), a unit conversion engine (20+ energy units, all normalised via EJ), and multiple PowerBI export formats (flat, star-schema, pivot, comparison).

---

## Architecture

### Core Data Model (`models.py`)

Every data point from any provider is normalised into an `EnergyRecord`:

```
EnergyRecord:
  provider      → IEA, BP, Shell, OPEC, ExxonMobil, S&P Global
  publication   → WEO 2024, Energy Outlook 2024, etc.
  scenario      → STEPS, NZE, Current Trajectory, Sky 2050, etc.
  category      → Primary Energy, Total Final Consumption, etc.
  fuel          → Oil, Gas, Coal, Renewables, etc.
  region        → World, OECD, Asia Pacific, etc.
  year          → 2030, 2040, 2050
  value         → numeric
  unit          → EJ, Mtoe, mmbbl/d, etc. (original from source)
  subcategory   → optional (Transport, Industry, etc.)
```

### Unit Conversion Engine (`units.py`)

All conversions route through EJ as the canonical base:

```
source_unit → EJ → target_unit
```

Key conversion factors:
- 1 Mtoe = 0.04187 EJ
- 1 mmbbl/d ≈ 2.117 EJ/year
- 1 bcm = 0.0375 EJ
- 1 Quad = 1.05506 EJ
- 1 TWh = 0.0036 EJ

Users set per-fuel display preferences (e.g. Oil in mmbbl/d, Gas in bcm) via `UnitPreferences`. Defaults to EJ for everything.

### Parser Architecture (`parsers/`)

Plugin-based registry pattern:

```
BaseParser (ABC)
  ├── IEAParser      → WEO free/extended datasets
  ├── BPParser       → Energy Outlook + Statistical Review
  ├── ShellParser    → Sky, Waves, Archipelagos scenarios
  ├── OPECParser     → World Oil Outlook, MOMR, ASB
  ├── ExxonMobilParser → Global Energy Outlook
  ├── SPGlobalParser → S&P Global Commodity Insights
  └── GenericParser  → Flexible fallback for any format
```

Each parser:
1. Auto-detects its provider from filename and sheet structure
2. Handles both wide-format (years as columns) and long-format (year as column)
3. Identifies scenarios, fuels, regions via keyword matching
4. Returns `list[EnergyRecord]`

### Data Store (`store.py`)

JSON-backed persistence (no database dependency):
- `data/records.json` — all records with dataset_id tags
- `data/datasets.json` — metadata per upload
- `data/unit_prefs.json` — user's unit preferences

Query engine supports filtering by: provider, scenario, category, fuel, region, year range. Automatic unit conversion on query.

### PowerBI Export (`exporters/powerbi.py`)

Four export formats:
1. **Flat** — Single denormalised table (CSV or Excel). Direct PowerBI import.
2. **Star Schema** — Fact table + dimension tables. For proper PowerBI data modelling.
3. **Pivot** — Wide format with years as columns. For direct chart creation.
4. **Comparison** — Separate sheets per scenario/provider. Side-by-side analysis.

### CLI (`cli.py`)

Commands:
- `upload <file> [--provider <name>]` — Parse and store a spreadsheet
- `list` — Show all uploaded datasets
- `query [filters]` — Search across all data with table/CSV/JSON output
- `export <output> [filters] [--format flat|star|pivot|comparison]` — PowerBI export
- `units [--default EJ] [--set Oil=mmbbl/d]` — Manage unit preferences
- `info <id>` / `remove <id>` — Dataset management
- `providers` / `filters` — Discovery commands

---

## Workflow: Using the Tool

### 1. Upload a new dataset

```bash
python cli.py upload ~/Downloads/WEO2024_AnnexA.xlsx
python cli.py upload ~/Downloads/bp-energy-outlook-2024-chart-data-pack.xlsx
python cli.py upload ~/Downloads/shell-sky-2050-data.xlsx --provider shell
python cli.py upload ~/Downloads/opec-woo-2024.xlsx
python cli.py upload ~/Downloads/global-outlook-data-2024.xlsx --provider exxonmobil
python cli.py upload ~/Downloads/sp-global-scenarios.xlsx --provider spglobal
```

### 2. Set unit preferences

```bash
python cli.py units --default EJ
python cli.py units --set Oil=mmbbl/d --set Gas=bcm --set Coal=Mtce
```

### 3. Query the data

```bash
python cli.py query --category "Primary Energy" --fuel Oil --year-min 2030
python cli.py query --provider IEA --scenario STEPS --format json
python cli.py query --region "Asia Pacific" --fuel Gas
```

### 4. Export for PowerBI

```bash
python cli.py export powerbi_data.csv --format flat
python cli.py export powerbi_model.xlsx --format star
python cli.py export scenario_comparison.xlsx --format comparison --compare-by scenario
python cli.py export pivot_view.xlsx --format pivot --category "Primary Energy"
```

---

## Test Coverage

53 tests covering:
- Unit conversion accuracy (Mtoe↔EJ, mmbbl/d↔EJ, bcm↔EJ, Quad↔EJ, etc.)
- Unit normalisation and alias resolution
- Unit preference persistence and application
- Data store CRUD operations and persistence
- Query filtering (provider, scenario, fuel, region, year, category)
- Unit conversion during query
- Parser registry and auto-detection
- IEA wide and long format parsing
- BP statistical review parsing
- Shell, OPEC, ExxonMobil filename detection
- Generic parser wide and long formats
- End-to-end parse → store → export pipeline

---

## Supported Providers

| Provider | Scenarios | Units | Regional |
|----------|-----------|-------|----------|
| **IEA** | STEPS, APS/CPS, NZE, SDS | Mtoe, EJ, TWh, Mt CO2 | Yes |
| **BP** | Current Trajectory, Below 2°C, Net Zero, Rapid | EJ, Mtoe, mmbbl/d | Yes |
| **Shell** | Sky, Sky 1.5, Sky 2050, Waves, Islands, Archipelagos | EJ | Yes (100 regions) |
| **OPEC** | Reference Case, High/Low Growth | mmbbl/d, mboe/d | Yes |
| **ExxonMobil** | Single base case | Quads, EJ | Yes (~100 regions) |
| **S&P Global** | Base Case, Accelerated Transition, etc. | Various | Yes |
| **Generic** | Auto-detected | Auto-detected | If present |

---

## Next Steps

1. **Web UI** — Flask/FastAPI interface for upload and query (replacing CLI for non-technical users)
2. **Scheduled refresh** — Watch a directory for new uploads, auto-parse
3. **PowerBI DirectQuery** — REST API for live PowerBI connections
4. **Data validation** — Cross-check totals between providers
5. **Visualisation** — Built-in chart generation for quick preview
