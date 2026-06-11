# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Jizzarr is a single-user desktop web application (Flask + SQLite) for managing adult content metadata. It integrates with **ThePornDB (TPDB)** for metadata and **Stash** for local library management, running locally at `http://127.0.0.1:6900`.

## Commands

```bash
# Install dependencies
poetry install

# Run the application
poetry run python jizzarr/app.py
# or via the configured script entry point
poetry run jizzarr

# Lint (ruff - the only dev tool configured)
poetry run ruff check jizzarr/
poetry run ruff format jizzarr/
```

There is no test suite. No Makefile.

## Architecture

### Package Layout

```
jizzarr/
├── app.py          # All Flask routes (~1700 lines) — the core of the app
├── models.py       # SQLAlchemy ORM models
├── config.py       # Flask/SQLAlchemy configuration
├── watcher.py      # File system watcher for auto-tagging downloaded files
├── search_stash.py # Stash GraphQL client utilities
└── web/
    ├── templates/  # Jinja2 HTML pages (index, collection, config, logs, stats)
    └── static/     # Per-page CSS files + script.js (vanilla JS, ~610 lines)
```

### Data Models (`models.py`)

- **Config** — key/value store for app settings (`tpdbApiKey`, `stashEndpoint`, `stashApiKey`, `downloadFolder`)
- **Site** — a studio/site from TPDB with a `uuid`, `name`, `logo`, and optional `home_directory`
- **Scene** — a scene belonging to a `Site`; tracks `status`, `local_path`, `foreign_guid` (TPDB UUID, indexed), and JSON fields for `performers`, `genres`, `images`
- **LibraryDirectory** — user-configured root paths scanned for matching files
- **Log** — audit trail entries streamed to the frontend via SSE

### Request/Response Flow

All business logic lives in `app.py`. The frontend (vanilla JS in `script.js`) calls REST endpoints and renders results. There is no JS build step — assets are served directly by Flask from `web/static/`.

Long-running operations (populating from Stash, scanning libraries) run in background threads and push progress via **Server-Sent Events** (`/progress` and `/log_stream` endpoints).

### Scene Matching System

Two complementary strategies in `app.py`:

1. **UUID matching** — reads a custom iTunes tag (`----:com.apple.iTunes:TPDB_SCENE_GUID`) from MP4 files using `mutagen`; looks up the GUID in `Scene.foreign_guid`
2. **Fuzzy matching** — scores candidate files against scene title, date, performers, and duration using `fuzzywuzzy`; returns ranked suggestions

The watcher (`watcher.py`) monitors the download folder and applies both strategies automatically when new files appear.

### Async TPDB Fetching

Scene metadata is fetched concurrently from TPDB using `asyncio` + `aiohttp`. The pattern throughout `app.py` is to gather a list of coroutines and run them with `asyncio.run()` inside a request handler or background thread.

### Stash Integration

`search_stash.py` provides a thin GraphQL client. `app.py` uses it to query Stash scenes and performers, then maps results to local `Site`/`Scene` records. Populate-from-Stash runs in a dedicated thread with a stop-flag (`stop_populate_sites`) checked in the loop.

## Key Conventions

- **Linter**: `ruff` with `quote-style = 'single'`, `line-length = 320`, rules E+F (E501 and E722 ignored). Match these when writing Python.
- **Database**: SQLite only; `jizzarr/instance/jizzarr.db` is the runtime file. Use SQLAlchemy sessions via the `db` object from `app.py`; the app uses `with app.app_context()` guards around all DB work in background threads.
- **Logging**: Use `log_to_db(level, message)` (defined in `app.py`) rather than `print` or the stdlib logger, so entries appear in the Logs page and SSE stream.
- **No authentication**: The app assumes a single local user; do not add auth unless explicitly requested.
- **Frontend**: Vanilla JS + Bootstrap 5 + Toastify for notifications. No framework, no build step. Keep it that way unless explicitly asked to change.
