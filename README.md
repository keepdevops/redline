# REDLINE

Financial market data conversion and management tool for Stooq-style OHLCV files and related tabular formats. Owned by **Bret Kuhne, Coficube LLC**.

> This repository is the original REDLINE. It has been superseded by CofiDataLens (private). Product page: [keepdevops.github.io/redline](https://keepdevops.github.io/redline/)

REDLINE loads market data (especially Stooq `.txt`), cleans and normalizes it to a fixed OHLCV schema, stores it in DuckDB, converts between supported file formats, and exposes a Tkinter GUI for browsing and exporting. A thin CLI and Docker helpers are included.

## What it does

- **Load** CSV, TXT (Stooq), JSON, DuckDB, Parquet, Feather, and Keras `.h5` model files via `DataLoader.load_file_by_type` / `EXT_TO_FORMAT` in `data_module.py` (and the shared copy in `data_module_shared.py`).
- **Save / convert** to CSV, TXT, JSON, Feather, Parquet, DuckDB, Keras `.h5`, NumPy `.npz` (`tensorflow` save type), and Polars-written Parquet via `save_file_by_type`.
- **Normalize Stooq TXT** into schema columns: `ticker`, `timestamp`, `open`, `high`, `low`, `close`, `vol`, `openint`, `format`.
- **GUI** (`StockAnalyzerGUI`): Data Loader and Data View tabs — multi-file select, format settings, date range and ticker balancing, preview / preprocess / merge / analyze, paginated TreeView, search, virtual scrolling, SQL-like filter builder, export, stats, and clipboard helpers.
- **DuckDB** as the primary shared store (`data_config.ini` → `db_path`).
- **Optional Keras / NumPy hooks** for model load and array export (requires TensorFlow / NumPy).

## Supported formats

Verified against `DataLoader.EXT_TO_FORMAT`, `FORMAT_DIALOG_INFO`, `load_file_by_type`, and `save_file_by_type` in `data_module.py`. Round-trip save→load was exercised for CSV, JSON, Parquet, Feather, and DuckDB (pandas / pyarrow / duckdb installed). TXT load expects Stooq column names (`<DATE>`, `<OPEN>`, …). Keras and full TensorFlow were not run in that check.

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
| `python3 data_module.py` | Argparse `--task` (`gui` default, also `load` / `convert` / `preprocess`). **`gui` launches the Tkinter app.** `load`, `convert`, and `preprocess` currently only log completion (stubs). |
| `python3 main.py` | GUI via `StockAnalyzerGUI` from `data_module_shared` |
| `python3 main_refactored.py` | GUI via modular `gui_main` / `data_loader` stack (also the Docker `CMD`) |
| `python3 main_cli.py` | Non-GUI Stooq pass: loads up to 5 `*.txt` from `data/stooq_import/` |
| `python3 web_gui.py` | Simple local HTTP status/process UI |
| `./run_gui.bash` (and ARM variants) | Docker + X11 helpers for macOS |

`data_module.py` is a **single file**, not a package. There is no `__main__.py`. Use:

```bash
python3 data_module.py --task=gui
python3 data_module.py --task=load
python3 data_module.py --task=convert
python3 data_module.py --task=preprocess
```

Do **not** use `python3 -m data_module` — that fails because `data_module` is not an importable package module entry.

## Quick start

### Local (GUI)

```bash
# Core scientific stack (TensorFlow optional; needed for keras/.h5 and some adapters)
pip install pandas numpy duckdb pyarrow polars sqlalchemy scikit-learn
# Optional: tensorflow, psutil, tkinter (system package python3-tk)

python3 data_module.py --task=gui
# or
python3 main.py
```

### Docker (as packaged)

```bash
# Image installs pandas, numpy, sqlalchemy, duckdb, pyarrow, polars, tensorflow, scikit-learn
# Default CMD: python3 main_refactored.py
./run_gui.bash          # macOS XQuartz + Docker helper
./run_cli_arm.bash      # ARM CLI / Stooq import helper
```

Config defaults live in `data_config.ini` (`db_path`, `csv_dir`, `json_dir`, `parquet_dir`).

### Stooq CLI sample

```bash
mkdir -p data/stooq_import
# place Stooq *.txt files there
python3 main_cli.py
```

## Notable GUI capabilities (code-backed)

Present in `data_module_shared.StockAnalyzerGUI` / related modules:

- Window sized to **1200×800**; Data Loader + Data View notebook tabs
- Multi-file browse, Select All / Deselect All, format auto-detect from extension
- Input/output format comboboxes, date range filter, ticker record balancing
- Background worker threads with progress updates
- Paginated TreeView (page sizes include 50–1000), ticker prev/next, search
- Virtual scrolling (`VirtualScrollingTreeview` + `DataSource`)
- Advanced filter / SQL-like query builder (`AdvancedQueryBuilder`)
- Export current page or all, remove files, statistics popups, clipboard copy
- Shortcuts such as Ctrl+F (search), Ctrl+A / Ctrl+C on the tree, F5 refresh
- Logging to `redline.log`; optional `psutil` memory readout and `gc.collect`

## Project layout (high level)

| Path | Purpose |
|------|---------|
| `data_module.py` | Monolithic loader + GUI + `--task` CLI |
| `data_module_shared.py` | Larger shared GUI / loader evolution |
| `data_loader.py`, `data_sources.py`, `gui_*.py`, `lazy_loader.py` | Refactored modules used by `main_refactored.py` |
| `main_cli.py` | Stooq TXT CLI smoke processor |
| `Dockerfile`, `run_*.bash` | Container and host runners |
| `docs/` | GitHub Pages product site |

## Documentation in-repo

- `GUI_TROUBLESHOOTING.md` — GUI / X11 notes
- `PERFORMANCE_IMPROVEMENTS.md` — performance notes
- `REDLINE_SOFTWARE_DESIGN.md` — design notes

## License

Apache License 2.0. Copyright 2026 Bret Kuhne, Coficube LLC. See [LICENSE](LICENSE).
