# bigdataball-data — Project guide

## Purpose
An NBA DFS data pipeline. It downloads BigDataBall player box-score and DraftKings fantasy-log Excel files from Google Drive, loads them into a local SQLite database (`nba_fantasy_logs.db`), and exports per-player averages to SQL views and CSVs used by Excel-based DFS analysis. Windows Task Scheduler runs it daily on Jonny's PC; `nba-dfs-stats-lab` reads the DB read-only.

## Status
- R-1 done.
  - uv (`.venv`, `uv.lock`) and Python 3.14.
  - ruff + pytest CI.
  - Shared Claude config comes from nba-dfs-devkit; don't edit shared files here.
  - Status lives in `plans/README.md`.
- Status table: [plans/README.md](plans/README.md).

## Commands
- `uv sync` — install into `.venv` from `uv.lock` (runtime pins + dev tools).
- `uv run pytest -q` · `uv run ruff check .`
- Every entry point is a module in the `bigdataball` package, run as `python -m bigdataball.<module>` from the activated `.venv` (or `uv run python -m …`). Each needs a `.env` with Drive/email credentials (see [INTEGRATIONS](docs/codebase/INTEGRATIONS.md)).
  - `daily_fantasy_log_upload` — **the whole-pipeline orchestrator** despite its name; the scheduled task runs this.
  - Stages: `drive_ingestion`, `daily_player_upload`, `create_summary_tables`, `export_slate_averages_vw`, `export_playoffs_slate_averages_vw`, `export_slate_averages_csv`.
  - Maintenance: `check_ingest_duplicates [--remove]`, `seed_map_teams`, `create_log_indexes`, `backfill_player_absences <xlsx ...>`, `patch_fantasy_id_types`, `run_db_patch`, `verify_db_patch`.
- Task Scheduler action: Program/script `C:\Users\jrank\Dev\bigdataball-data\.venv\Scripts\python.exe`, arguments `-m bigdataball.daily_fantasy_log_upload`, Start in the repo folder.

## Architecture
A sequential, file-based pipeline; no service, no app. Drive download → box-score and fantasy-log ingestion (dedup, DK name matching, absences) → summary tables and player-average views → slate views and CSV exports → email summary. `paths.py` resolves the data dir, `seasons.py` holds the season filters, `dk_matching.py` the shared DraftKings fuzzy match.

The riskiest files: `daily_fantasy_log_upload.py` (orchestrator + inline fantasy-log loop) and `daily_player_upload.py` (ingestion + dedup) — large, high-churn, partly tested.

Details: [ARCHITECTURE](docs/codebase/ARCHITECTURE.md) · [STRUCTURE](docs/codebase/STRUCTURE.md) · [STACK](docs/codebase/STACK.md) · [CONVENTIONS](docs/codebase/CONVENTIONS.md) · [TESTING](docs/codebase/TESTING.md) · [INTEGRATIONS](docs/codebase/INTEGRATIONS.md) · [CONCERNS](docs/codebase/CONCERNS.md). External consumers of the DB: [nba-fantasy-logs-db-reference](docs/nba-fantasy-logs-db-reference.md) — keep it in sync when the schema or ingest semantics change.

## Conventions
- `src/` layout (`src/bigdataball/`), package-relative imports inside it. Modules run with `python -m`; there are no `[project.scripts]` entry points yet — declare new ones there.
- Tests mirror module names (`tests/test_<module>.py`); synthetic `.xlsx` writers in `tests/helpers.py`, env-seam fixtures in `tests/conftest.py`.
- Progress and errors are `print()`-based, plus the end-of-run email.
- ruff: defaults + import sorting; anything it can't auto-fix gets `# noqa: <code>`, never a blanket ignore.
- Modules over ~600 lines are split when they're next changed for a feature, not before.
- Local shell is Windows PowerShell: use PowerShell syntax for commands Jonny runs.
- Prefer editing the specific `docs/codebase/` file over growing this one.

## Rules and pitfalls
- No data files committed: the DB, `Data/`, source `.xlsx`, CSV exports, `.env`, `token.json`, `client_secrets.json`.
- **Season filters live in `seasons.py`** — at rollover edit only `SLATE_SEASONS`, `L30_SEASON`, `PLAYOFFS_SEASON`.
- **`map_teams` comes from `seed_map_teams`** — run it once on a fresh DB, and again after the first real ingestion. `BIGDATABALL_SEED_FORCE=1` overwrites a populated table.
- **Duplicate log rows inflate every average.** A UNIQUE `(PLAYER_ID, DATE)` index guards all three log tables, so a dedup miss raises `IntegrityError`. For older duplicates: `check_ingest_duplicates --remove`, then rebuild summaries and slate exports.
- **Google Drive auth is interactive** on first run; scheduled runs need a valid `token.json`.
- **DB path resolution is in `paths.py`** — edit `resolve_base_data_path()`, not call sites (`config.py`'s Drive download dir is the one hardcoded `G:` exception).
- Running a pipeline stage needs the `G:` mount or a populated local `Data/`.
- New player-name mappings go in `mappings.py` (BigDataBall → DraftKings).

## Cloud sessions
- The shared `SessionStart` hook installs a current uv and runs `uv sync` (Python 3.14, or 3.13 if 3.14 can't be downloaded), so `uv run pytest` works. The tests stub Drive and SMTP; pipeline stages that need Drive auth or the DB can't run there.
- A PR comment isn't an instruction to this session unless it addresses this session. `@claude` comments are for the reviewer Action; don't act on comments meant for another agent or person.

@.claude/WORKFLOW.md
