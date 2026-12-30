# REDLINE

Financial market data conversion and management tool for Stooq-style OHLCV files and related tabular formats. Owned by **Bret Kuhne, Coficube LLC**.

> This repository is the original REDLINE. It has been superseded by CofiDataLens (private). Product page: [keepdevops.github.io/redline](https://keepdevops.github.io/redline/)

REDLINE loads market data (especially Stooq `.txt`), normalizes it toward a fixed OHLCV schema, converts between supported file formats, and exposes a Tkinter GUI for browsing and exporting. A thin CLI and Docker helpers are included.

## What it does

- **Load** CSV, TXT (Stooq), JSON, DuckDB, Parquet, Feather, and Keras `.h5` model files via `DataLoader.load_file_by_type` / `EXT_TO_FORMAT` in `data_module.py` (and the shared copy in `data_module_shared.py`). Preview File and Preprocess File in the GUI use this path.
- **Save / convert** to CSV, TXT, JSON, Feather, Parquet, DuckDB, Keras `.h5`, NumPy `.npz` (`tensorflow` save type), and Polars-written Parquet via `save_file_by_type` (`data_module_shared.py` also saves `pyarrow` as Parquet).
- **Normalize Stooq TXT** into schema columns: `ticker`, `timestamp`, `open`, `high`, `low`, `close`, `vol`, `openint`, `format`.
- **Full GUI** (`data_module_shared.StockAnalyzerGUI`): Data Loader and Data View tabs — multi-file select, format settings, date range and ticker balancing, preview / preprocess / merge / analyze, paginated TreeView, search, export, stats, and clipboard helpers. See caveats below for merge, virtual scrolling, filters, and DuckDB.
- **Older GUI** (`data_module.StockAnalyzerGUI`): simpler Data Loader / Data View notebook without virtual scrolling or the advanced filter builder.
- **DuckDB** appears as an I/O format and as a temporary batch file during large merges. `data_config.ini` defines `db_path`, and `save_to_shared` / `write_shared_data` can write that store, but **the GUI never calls those methods**.
- **Keras / NumPy hooks** for model load and array export (TensorFlow is imported at module load; see Installation).

## Supported formats

Verified against `DataLoader.EXT_TO_FORMAT`, `FORMAT_DIALOG_INFO`, `load_file_by_type`, and `save_file_by_type` in `data_module.py`. Round-trip save→load was exercised for CSV, JSON, Parquet, Feather, and DuckDB (pandas / pyarrow / duckdb installed). TXT load expects Stooq column names (`<DATE>`, `<TIME>`, `<OPEN>`, …). Keras model I/O was not run in that check.

### Inputs (extension → loader)

| Extension | Format key | Notes |
|-----------|------------|--------|
| `.csv` | `csv` | `pd.read_csv` |
| `.txt` | `txt` | Tab/comma CSV + Stooq column standardization |
| `.json` | `json` | JSON Lines, then plain JSON fallback |
| `.duckdb` | `duckdb` | First table, `LIMIT 100` on load-by-type |
| `.parquet` | `parquet` | |
| `.feather` | `feather` | |
| `.h5` | `keras` | `tf.keras.models.load_model` (model file, not tabular HDF5) |

`FORMAT_DIALOG_INFO` also lists `.npz` (`tensorflow`) for file dialogs. There is **no** `.npz` entry in `EXT_TO_FORMAT`, and `load_file_by_type` does not load NPZ.

### Outputs (`save_file_by_type`)

| Format key | Typical extension | Notes |
|------------|-------------------|--------|
| `csv` | `.csv` | |
| `txt` | `.txt` | Tab-separated |
| `json` | `.json` | Records, lines=True |
| `feather` | `.feather` | |
| `parquet` | `.parquet` | |
| `duckdb` | `.duckdb` | Table `tickers_data` |
| `keras` | `.h5` | Builds and saves a small Sequential model shaped by column count |
| `tensorflow` | `.npz` | `np.savez` of the frame values |
| `polars` | `.parquet` | Writes Parquet via Polars |

**Not supported** (despite older README claims): Pickle and tabular HDF5 export. Keras `.h5` is model I/O, not a general HDF5 table writer.

## Entry points

| Entry | Role |
|-------|------|
| `python3 data_module_shared.py --task=gui` | **Recommended.** Full Tkinter GUI. Same `--task` choices as below; `load` / `convert` / `preprocess` are stubs. |
| `python3 data_module.py --task=gui` | Older, simpler Tkinter GUI in the monolithic module. `--task` also accepts `load` / `convert` / `preprocess` (stubs that only log completion). |
| `python3 main.py` | GUI via `StockAnalyzerGUI` from `data_module_shared` (full GUI) with `DataLoader` from `data_module` |
| `python3 main_refactored.py` | GUI via modular `gui_main` / `data_loader` stack (also the Docker `CMD`) |
| `python3 main_cli.py` | Non-GUI Stooq pass: loads up to 5 `*.txt` from `data/stooq_import/` |
| `python3 web_gui.py` | Local HTTP status UI; its Process action runs `docker run … redline_arm python3 /app/data_module.py --task=load` (the stub load task) |
| `./run_gui.bash` | Docker + X11 helper for macOS; expects a prebuilt `redline_arm` or `redline_x86` image and runs `data_module_shared.py --task gui` |

Examples:

```bash
# Full GUI (recommended)
python3 data_module_shared.py --task=gui

# Older, simpler GUI
python3 data_module.py --task=gui

# Task stubs on either module (log completion only)
python3 data_module.py --task=load
python3 data_module.py --task=convert
python3 data_module.py --task=preprocess
```

`python3 -m data_module` also works when the repo root is on `PYTHONPATH` / the cwd (Python can run the top-level `data_module.py` as a module). The file form above is the documented invocation.

## Quick start

### Local (GUI)

```bash
# Required stack — TensorFlow is imported at import time by data_module*.py / data_adapter.py
# openpyxl is needed for Excel (.xlsx) export from the Data View dialog
pip install pandas numpy duckdb pyarrow polars sqlalchemy scikit-learn tensorflow openpyxl
# Also need Tk: system package python3-tk on Linux
# Optional: psutil (memory readout in the full GUI)

# Full GUI (native; no XQuartz required)
python3 data_module_shared.py --task=gui

# Older, simpler GUI
python3 data_module.py --task=gui

# Or
python3 main.py
```

XQuartz is **not** required for native local GUI runs. It is only needed for the Docker + X11 helpers on macOS (for example `./run_gui.bash`).

### Docker (as packaged)

```bash
# Build a local image first (required by run_gui.bash).
# WARNING: build_arm.bash and build_x86.bash both run `docker system prune`
# before `docker build`, which removes unused Docker data on the host.
./build_arm.bash    # tags redline_arm
# or
./build_x86.bash    # tags redline_x86

# Then launch GUI via X11 (macOS: needs XQuartz + Docker).
# run_gui.bash picks redline_arm or redline_x86 from uname and runs:
#   python3 /app/host/data_module_shared.py --task gui
./run_gui.bash

./run_cli_arm.bash  # ARM CLI / Stooq import helper (uses redline_arm)
```

The `Dockerfile` installs pandas, numpy, sqlalchemy, duckdb, pyarrow, polars, tensorflow, and scikit-learn (not `openpyxl`). Default `CMD` is `python3 main_refactored.py`.

Config defaults live in `data_config.ini` (`db_path`, `csv_dir`, `json_dir`, `parquet_dir`).

### Stooq CLI sample

```bash
mkdir -p data/stooq_import
# place Stooq *.txt files there
python3 main_cli.py
```

## Notable GUI capabilities (code-backed)

Present in `data_module_shared.StockAnalyzerGUI` (full GUI; also reached via `main.py`):

- Window sized to **1200×800**; Data Loader + Data View notebook tabs
- Multi-file browse, Select All / Deselect All, format auto-detect from extension
- Input/output format comboboxes, date range filter, ticker record balancing
- Background worker threads with progress updates
- Paginated TreeView (page sizes include 50–1000), ticker prev/next, search
- Preview File / Preprocess File use `load_file_by_type` (format-aware)
- **Merge/Consolidate Files** (`load_and_convert` / `LazyFileLoader.process_batch`) reads every input with **`pd.read_csv`** (both the ≤50-file path and the >50-file lazy path). JSON, Parquet, Feather, and DuckDB selections fail there unless they happen to parse as CSV. After load it can filter by date, balance tickers, drop duplicates, and optionally drop missing-value rows, then save via `save_file_by_type`. It does **not** call `clean_and_select_columns` (that helper runs only inside the unused `save_to_shared` / `write_shared_data` paths).
- **Virtual scrolling:** a button calls `enable_virtual_scrolling` (swaps in `VirtualScrollingTreeview`), but the GUI never calls `load_data_with_virtual_scrolling`, so no data source is attached in normal use (that method is only exercised from tests).
- **Advanced filter / SQL-like query builder** (`AdvancedQueryBuilder`): `apply_advanced_filters` runs only when the current file path ends with `.duckdb`; otherwise it shows an error.
- **Export Current / Export All** both call `export_data`, which exports **currently visible** TreeView rows (`get_visible_data`); the save dialog offers **CSV, Excel (`.xlsx`), JSON, and Parquet**. Excel export needs **`openpyxl`**. The `current_page_only` argument is unused.
- Remove files, statistics popups, clipboard copy
- Shortcuts such as Ctrl+F (search), Ctrl+A / Ctrl+C on the tree, F5 refresh
- Logging to `redline.log`; optional `psutil` memory readout and `gc.collect`

`data_module.StockAnalyzerGUI` is the older, simpler GUI: Data Loader / Data View with browse, analyze, format settings, and related actions, but **without** virtual scrolling or `AdvancedQueryBuilder`.

## Project layout (high level)

| Path | Purpose |
|------|---------|
| `data_module_shared.py` | Full shared GUI / loader (recommended `--task=gui` entry) |
| `data_module.py` | Monolithic loader + older GUI + `--task` CLI |
| `data_loader.py`, `data_sources.py`, `gui_*.py`, `lazy_loader.py` | Refactored modules used by `main_refactored.py` |
| `main_cli.py` | Stooq TXT CLI smoke processor |
| `web_gui.py` | HTTP UI that shells into `redline_arm` with `--task=load` |
| `Dockerfile`, `build_*.bash`, `run_*.bash` | Image build and host runners |
| `docs/` | GitHub Pages product site |

## Documentation in-repo

- `GUI_TROUBLESHOOTING.md` — GUI / X11 notes
- `PERFORMANCE_IMPROVEMENTS.md` — performance notes
- `REDLINE_SOFTWARE_DESIGN.md` — design notes

## License

Apache License 2.0. Copyright 2026 Bret Kuhne, Coficube LLC. See [LICENSE](LICENSE).
