# RowSlate — Parquet, SQLite, Excel, CSV & JSONL Viewer + Visual Git Diff

**Zero-dependency, local-first data workbench for VS Code, Cursor, Windsurf, and Open VSX editors.**

- **Install in VS Code:** [VS Code Marketplace (`lukaslabs.rowslate`)](https://marketplace.visualstudio.com/items?itemName=lukaslabs.rowslate) — `code --install-extension lukaslabs.rowslate`
- **Install in Cursor / Windsurf / VSCodium (Verified Publisher on Cursor & Open VSX):** [Open VSX Registry (`lukaslabs.rowslate`)](https://open-vsx.org/extension/lukaslabs/rowslate) — `cursor --install-extension lukaslabs.rowslate`
- **67-Second Demo Video:** [Watch on YouTube](https://youtu.be/832XRkKoM8E) · **Offline `.vsix`:** [GitHub Releases](https://github.com/oneguo-boop/rowslate/releases/latest)
- **Zero-Upload Browser Companions (with 1-click offline sample files):** [Parquet Viewer](https://lukaslabs.top/tools/parquet-viewer) · [Excel / CSV / Parquet Visual Diff](https://lukaslabs.top/tools/excel-csv-diff)

Open multi-gigabyte **Apache Parquet**, **SQLite** (`.sqlite`, `.sqlite3`, `.db`, Cursor `state.vscdb`), **Excel** (`.xlsx`), **CSV/TSV**, and **JSONL/NDJSON** files right inside your editor—with **no 200 MB paywall**, **no native binary crashes**, and **primary-key Visual Git Diff** for binary and tabular files.

![RowSlate Visual Git Diff & Multi-GB Data Grid inside VS Code and Cursor](https://lukaslabs.top/images/rowslate-workbench.png)

### Measured Real-File Benchmarks (2-vCPU ARM Linux · Pure JS + WASM)

![RowSlate Real-File Benchmarks: 254.5 MB SQLite in 1.0s, 2.6M-row CSV in 3ms seek, 200k-row Parquet in 38ms](https://lukaslabs.top/images/press/rowslate-slide-2-benchmarks.png)

[![Watch 67-Second RowSlate Walkthrough on YouTube](https://lukaslabs.top/images/rowslate-video-thumb.png)](https://youtu.be/832XRkKoM8E)

---

## Why Developers Switch to RowSlate

| Pain Point | Typical Extensions | RowSlate |
|---|---|---|
| **Large SQLite / `.vscdb` files (>200 MB)** | Crashes or hard-blocks with *"Database is too large"* | Custom 4 KB paged disk VFS — opens >250 MB / GB-scale DBs in milliseconds |
| **Parquet on Windows / Apple Silicon / Remote-SSH** | Native C++ / Python / Arrow dependency errors; ZSTD/nested types fail | 100% pure JS/WASM random-access reader (`ZSTD`, `LZ4`, `Snappy`, `Gzip`, `Brotli`, `DECIMAL`, `INT64`, nested structs) |
| **Git Diff on `.xlsx`, `.parquet`, `.sqlite`, `.csv`** | *"Unable to view binary file"* or unreadable full-file red/green line diff | **1-click Visual Git Diff vs HEAD** with automatic Primary-Key row alignment & cell-level highlights |
| **Plain text hijacking** | Overrides your text editor for small `.csv` / `.jsonl` files | Binary formats open by default; `.csv`/`.jsonl` stay plain text with a 1-click **Open in RowSlate Grid** button |
| **Privacy & Telemetry** | Cloud sign-in walls or hidden analytics | **100% local & offline**. Free makes zero network requests. No account required. |

---

## Key Features

### Multi-Format Streaming Data Grid (Free — Unlimited File Size)
- **Apache Parquet (`.parquet`)**: Instant metadata, row-group & codec inspection, lazy byte-range paging across millions of rows.
- **SQLite (`.sqlite`, `.sqlite3`, `.db`, `.s3db`, `.vscdb`)**: Multi-table & view explorer, SQL-level search/sort/filter, read-only SQL console.
- **Excel (`.xlsx`)**: Multi-sheet viewer with dates, shared strings, formulas, and zero external dependencies.
- **CSV / TSV / JSONL / NDJSON**: Streaming byte-offset milestone indexer (handles 1M+ rows smoothly), RFC 4180 multiline quote support, malformed-line resilience.

### Primary-Key Visual Diff & Git SCM Integration
- Right-click any `.xlsx`, `.csv`, `.parquet`, `.sqlite`, or `.jsonl` file in Explorer or Source Control → **RowSlate: Visual Git Diff vs HEAD**.
- Or pick any two workspace files (even cross-format, e.g. `export.parquet` vs `export.csv`) → **RowSlate: Compare Two Data Files**.
- Auto-detects primary key columns (or lets you choose any key / positional mode) so inserted rows at the top or reordered columns never break your diff.

---

## Free vs. RowSlate Pro

- **Free ($0 — Forever, Zero Network Calls)**
  - Unlimited file size viewing across Parquet, SQLite, Excel, CSV, TSV, and JSONL
  - Virtual-paged grid, search, sort, schema/metadata viewer
  - Visual Table Diff & Git HEAD Diff up to **5,000 rows**
  - Single-table export (CSV, JSONL, Markdown) up to **10,000 rows**
  - Read-only SQLite `SELECT` console (first 1,000 rows) + 3-column profiler preview
- **RowSlate Pro ($29 lifetime · $19/year · $6.99/month · 14-day money-back guarantee · up to 3 devices)**
  - **Unlimited-row Visual Table Diff & Git Diff**
  - **Audit-Grade Diff Report Exports**: self-contained interactive **HTML report**, highlighted **Excel (`.xlsx`) diff workbook**, and transactional **SQLite migration `.sql` script**
  - **SQLite Safe Inline Editing** (staged edits + automatic `.bak` backup before commit) & full read/write SQL console
  - **Unlimited Large-File Export & Format Conversion** (`Parquet`, `SQLite`, `CSV`, `JSONL`, `XLSX`)
  - **Full Column Data Profiler** (null %, distinct count, min/max/mean, top-K distributions)

Get a license key at [lukaslabs.top/pricing#rowslate](https://lukaslabs.top/pricing#rowslate) — or try our free browser-local companion tools at [lukaslabs.top/tools/](https://lukaslabs.top/tools/).

---

## Privacy

- **Free makes zero network requests.** Your files never leave your computer.
- **Pro license validation** contacts `https://lukaslabs.top/api/license` only when you activate a key, once per day to verify status, and when you deactivate a device. Your license key is stored in VS Code's OS keychain (`SecretStorage`) and continues working offline for a 7-day grace window.
- Questions or bug reports: `support@lukaslabs.top`
