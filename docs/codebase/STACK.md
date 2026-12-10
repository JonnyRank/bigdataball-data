# STACK

## Language & Runtime

- **Language:** Python. `.python-version` pins **3.14** (local `.venv`, created by `uv sync`); `pyproject.toml` declares `requires-python = ">=3.13"`. CI tests **3.13 and 3.14** (`.github/workflows/ci.yml`); 3.13 is the documented cloud fallback.
- **Platform:** Primary development/runtime environment is Windows 11 (paths like `G:\My Drive\...` are hardcoded; see `config.py:7`). CI runs on `ubuntu-latest` (`.github/workflows/ci.yml`).
- **Project type:** Installable `bigdataball` package (src layout, `src/bigdataball/`) of standalone scripts. No web service, no app, not published to PyPI. Every module is importable from the package and runnable via `python -m bigdataball.<module>` (each has an `if __name__ == "__main__"` guard).

## Dependency Management

- **uv** (R-1). Runtime deps are `[project] dependencies` in `pyproject.toml`, fully pinned (`==`; the former `requirements.txt` pip freeze, same pins). Dev deps are `[dependency-groups] dev` (pytest 9.1.1, ruff 0.15.18). `uv.lock` is committed; CI and the reviewer run `uv sync --locked`.
- `uv sync` installs into `.venv\`. If something needs a requirements file, generate it with `uv export`.
- Build backend: setuptools (src layout). No `setup.py`, `setup.cfg`, `Pipfile`, or `poetry.lock`.

## Runtime Dependencies (`pyproject.toml`)

Fully pinned. Key direct dependencies (the rest are transitive):

| Package | Version | Role |
|---------|---------|------|
| `pandas` | 2.3.3 | DataFrame ETL — read Excel/CSV, transform, `to_sql`/`read_sql` |
| `numpy` | 2.3.5 | Vectorized calcs in `create_summary_tables.py` (`np.select`, `np.where`) |
| `SQLAlchemy` | 2.0.44 | Engine/`text()` DB access in most scripts |
| `openpyxl` | 3.1.5 | Excel `.xlsx` reading engine for pandas |
| `thefuzz` | 0.22.1 | Fuzzy player-name matching (DraftKings → DB) |
| `RapidFuzz` | 3.14.3 | Fast backend used by `thefuzz` |
| `google-api-python-client` | 2.187.0 | Google Drive API (file list/download) |
| `google-auth-oauthlib` | 1.2.3 | 3-legged OAuth installed-app flow |
| `google-auth` / `google-auth-httplib2` | 2.41.1 / 0.3.0 | Google auth + transport |
| `python-dotenv` | 1.2.1 | Loads `.env` into `config.py` |
| `requests` | 2.32.5 | HTTP (transitive use via google libs / general) |

Standard-library modules used directly: `sqlite3` (raw access in `check_ingest_duplicates.py`, `run_db_patch.py`, `verify_db_patch.py`, `create_log_indexes.py`), `smtplib` + `email.message` (`email_notifier.py`), `argparse`, `glob`, `os`, `io`, `datetime`.

## Dev / Test Tooling

- **pytest** 9.1.1 and **ruff** 0.15.18 (`[dependency-groups] dev`, installed by default with `uv sync`).
- `[tool.pytest.ini_options]` in `pyproject.toml` sets `pythonpath = ["src"]` and `testpaths = ["tests"]`.

## Linting / Formatting

- **ruff 0.15.18**, configured in `pyproject.toml` `[tool.ruff]` (identical in all three NBA repos, R-1 §3.6): target `py313`, `extend-exclude = [".claude", "deprecated"]`, ruff's default rules plus `I` (import sorting). CI runs `uv run ruff check .`. Anything ruff can't auto-fix gets `# noqa: <code>`.
- The R-1 auto-fix commit is listed in `.git-blame-ignore-revs`.
- No format gate (`ruff format --check`) and no local pre-commit hook (R-1 §4); plan 018 is done via R-1 and 021 is closed.

## Evidence

- `pyproject.toml` (`[project] dependencies`, `[dependency-groups] dev`, `[tool.pytest.ini_options]`, `[tool.ruff]`), `uv.lock`, `.python-version`
- `.github/workflows/ci.yml` (ubuntu-latest, Python 3.13 + 3.14, `uv sync --locked`, shared-file check, ruff, pytest)
- `config.py:7` (hardcoded Windows `G:` path)
- `check_ingest_duplicates.py:72-76` (stdlib `sqlite3`/`argparse` imports)
- `email_notifier.py:1-2` (`smtplib`, `email.message`)
