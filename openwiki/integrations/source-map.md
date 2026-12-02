---
type: Reference
title: Source Map & Integration Points
description: Where everything lives in the codebase and the external touchpoints — file-by-file navigation keyed by responsibility, the full API surface, and the external integrations (Postgres/Supabase, Gmail SMTP, FastAPI Cloud, the OpenWiki GitHub Action) with their env/config contract.
tags: [source-map, navigation, backend, frontend, api-surface, integrations, deployment]
sources:
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-76524f4e00c120c9aa9c9390
    resource: repo://create_tables.py
  - id: openwiki-source-cb5451ecbfb2b6e0666dbc3a
    resource: repo://database.py
  - id: openwiki-source-1047363cf615000e4c9bb694
    resource: repo://frontend/package.json
  - id: openwiki-source-49b284af4abdb5084d5b9d09
    resource: repo://frontend/src/App.jsx
  - id: openwiki-source-c1b3e89d74bd2715617287c8
    resource: repo://frontend/src/DeductModal.jsx
  - id: openwiki-source-976cce2671f0f217275e3f31
    resource: repo://frontend/src/main.jsx
  - id: openwiki-source-e828310cceb581a07cef2a85
    resource: repo://frontend/src/Reports.jsx
  - id: openwiki-source-1c255feabbe58b8055271a72
    resource: repo://frontend/src/RestockModal.jsx
  - id: openwiki-source-833e692518af9eeaf8564cc6
    resource: repo://main.py
  - id: openwiki-source-47aa29ed50b918e91518a4a7
    resource: repo://models.py
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-e0407a790bbcbedb69a6ca50
    resource: repo://schemas.py
  - id: openwiki-source-7ed2d9b3005cd559f37189d1
    resource: repo://scripts/low_stock.py
generated: { by: "openwiki/0.7.1", at: "2026-12-02T01:39:54.009Z" }
verified:
  - by: openwiki/0.7.1
    at: 2026-12-02T01:39:54.009Z
---

# Source Map & Integration Points

This page maps the repo's source files by owned responsibility and documents the integration points between the app and the outside world: Postgres, Gmail SMTP, FastAPI Cloud, and the OpenWiki GitHub Action. The repo is compact, so this is a navigation aid, not a file inventory; for behavior and control flow see [Architecture overview](../architecture/overview.md), for domain vocabulary see [Domain concepts](../domain/concepts.md), and for runbooks see [Operations and workflows](../workflows/operations.md).

Per [AGENTS.md](../../AGENTS.md), source code is authoritative — treat these files as the source of truth over generated wiki text.

## Backend

- `main.py` — the FastAPI app and the single entrypoint. Owns **all routes** (see [API surface](#api-surface) below), the FIFO/expiry-ordered deduction logic for both weight and unit tracking, the five raw-SQL report queries, and frontend serving via `app.frontend("/", directory="frontend/dist")`. CORS is configured to allow the Vite dev origin `http://localhost:5173` (in production the frontend is same-origin, so no CORS applies).
- `database.py` — SQLAlchemy engine/session layer. Loads `.env` via `dotenv`, builds the engine from the `DATABASE_URL` environment variable, creates `SessionLocal`, and exposes `get_db` as the FastAPI dependency that every route uses.
- `models.py` — the SQLAlchemy schema: four tables (`Variety`, `Product`, `Batch`, `StockMovement`) and three enums (`Direction` with `IN`/`OUT`, `Reason` with `SALE`/`RESTOCK`/`CORRECTION`/`EXPIRED`, `TrackingType` with `WEIGHT`/`UNITS`). `Batch` timestamps its rows with `received_at`; `StockMovement` — the append-only movement ledger — is timestamped with `timestamp`. Both use a UTC `datetime.now(timezone.utc)` default.
- `schemas.py` — Pydantic request/response models. `BatchCreate` and `ProductDeduct` each enforce via a `model_validator` that exactly one quantity style is supplied (`grams_remaining`/`units_remaining`, or `grams`/`units`); `BatchOut` exposes `received_at`, `ScanRequest` carries only a `barcode` string.
- `create_tables.py` — one-off schema bootstrap that calls `Base.metadata.create_all` against the configured engine. Run it once against a fresh database (`python create_tables.py`); there are no Alembic migrations.
- `requirements.txt` — pins `fastapi[standard]`, `sqlalchemy`, `psycopg2-binary` (the Postgres driver), and `python-dotenv`.

**Schema note:** the two timestamp columns are named differently on purpose — `Batch.received_at` vs `StockMovement.timestamp`. The `/reports/last7` SQL and `scripts/low_stock.py` both reference `StockMovement.timestamp`, so they are consistent with the current schema.

## API surface

Every HTTP route lives in `main.py`. Method, path, and purpose:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/varieties` | List all varieties (with `tracking_type`). |
| POST | `/varieties` | Create a variety (`name`, `tracking_type`). |
| GET | `/products` | List all barcode-mapped products. |
| POST | `/products` | Create a product (`barcode` is the primary key, plus `variety_id`, optional `package_size_grams`). |
| GET | `/batches` | List all batches with remaining quantities and expiry dates. |
| POST | `/batches` | Create a restock batch; also writes a `RESTOCK`/`IN` movement against it. |
| POST | `/scan` | Barcode sale: deducts the whole `package_size_grams` (weight) or one unit from the earliest-expiring non-expired batch, writing `SALE`/`OUT` movements. Returns `status: "completed"` or `"stock_mismatch"`. |
| POST | `/deduct` | Manual removal by variety and quantity (grams or units), same expiry-ordered deduction, movements recorded under the pseudo-barcode `MANUAL`. |
| POST | `/batches/{batch_id}/discard` | Throw away an expired batch that still has stock; rejects a batch that is already at 0 (409) or not yet expired (409); writes an `EXPIRED`/`OUT` movement. |
| POST | `/batches/{batch_id}/correct` | Stock-count correction to an absolute `counted` value; the delta is recorded as a `CORRECTION` movement (`IN` if stock grew, `OUT` if it shrank). |
| GET | `/reports/stock-per-variety` | Sellable stock and active-batch count per variety, ordered by remaining stock. |
| GET | `/reports/fefo-next` | Next batch to use per variety: the minimum future expiry date with remaining stock. |
| GET | `/reports/expired-with-stock` | Expired batches that still hold stock. |
| GET | `/reports/waste` | Total quantity thrown away per variety (`EXPIRED` movements). |
| GET | `/reports/last7` | All movements in the last 7 days, joined to variety names. |
| — | `app.frontend("/", directory="frontend/dist")` | Serves the built SPA and its static assets; any non-API route falls back to the SPA. |

Deduction invariant (both `/scan` and `/deduct`): batches are locked `with_for_update()` and consumed strictly in `expiry_date` order, and only batches with `expiry_date >= today` are touched — a batch on its expiry day is still sellable. If weight stock runs short, `/scan` records the shortfall as an `OUT` movement with no `batch_id` and returns `stock_mismatch` so the discrepancy surfaces instead of silently vanishing.

## Frontend

- `frontend/src/main.jsx` — React entry point: mounts `<App />` inside `StrictMode` into the `#root` element.
- `frontend/src/App.jsx` — the dashboard shell. Polls `/varieties` and `/batches` on a 10-second interval (a failed poll never wipes already-loaded data), renders per-variety sections with expiry-urgency styling (`expired` / `critical` ≤ 3 days / `soon` ≤ 10 days / `fresh`), runs the barcode-scan flow, and adds discard and stock-correction actions on expired batches plus a client-side name search. A `view` state toggle ("Reports" button) switches the main panel between the stock dashboard and `<Reports />`.
- `frontend/src/Reports.jsx` — the reports view. Renders five report tables, each fetching its own endpoint via the `REPORTS` array config (`path`, column labels, per-column formatters). The `isWeight()` helper normalizes `tracking_type` casing between raw-SQL responses (`WEIGHT`, the enum name stored in the DB) and ORM/Pydantic responses (`weight`, the enum value).
- `frontend/src/RestockModal.jsx` — restock form; shows a grams or units field depending on the selected variety's `tracking_type` and POSTs a new batch to `/batches`.
- `frontend/src/DeductModal.jsx` — manual removal form; same tracking-type-driven field selection, POSTs to `/deduct`, and surfaces the `stock_mismatch` status returned by the API in the dashboard banner.
- `frontend/src/App.css` and `frontend/src/index.css` — presentation and layout.
- `frontend/package.json` — Vite/React toolchain: scripts `dev`, `build`, `lint` (oxlint), `preview`; React 19, Vite 8.
- `frontend/vite.config.js` — minimal Vite config (`@vitejs/plugin-react`); no dev proxy is configured, so `API_BASE` is empty and the frontend talks to same-origin `/` paths.

**Committed build artifact:** `frontend/dist` is committed to the repository on purpose — [frontend/.gitignore](../../frontend/.gitignore) excludes `dist` from the ignore list — because FastAPI Cloud serves it through `app.frontend()` and the deploy pipeline has no Node build step. Run `npm run build` in `frontend/` before committing any frontend change, or the live site won't pick it up. Correspondingly, `.fastapicloudignore` contains only `!frontend/dist`, which *un-ignores* `frontend/dist` so the deploy includes it.

## External integrations

### Postgres via `DATABASE_URL` (Supabase in production)
The only database touchpoint is `database.py`: `DATABASE_URL` is read from the environment (`.env` locally, not committed; FastAPI Cloud env vars in production), and `psycopg2-binary` is the driver, so the URL is a `postgresql://` DSN. The raw-SQL report queries use Postgres idioms (`current_date`, `now() - interval '7 days'`, `coalesce`), so the app is coupled to PostgreSQL — SQLite will not work. In production this is a Supabase Postgres instance ([README.md](../../README.md)).

### Gmail SMTP (`scripts/low_stock.py`)
`scripts/low_stock.py` is a standalone, deterministic alert job (no LLM involved), intended for scheduled/cron use rather than the live request path. It sums `SALE` movements over the last 7 days (joined to batches, filtered on `StockMovement.timestamp`), sums remaining stock per variety across all batches, projects days-until-empty as `remaining × 7 / consumed`, flags varieties projected under 5 days, and emails the owner via `smtp.gmail.com:587` with STARTTLS, logging in with the `GMAIL_ADDRESS` and `GMAIL_PASSWORD` environment variables. Both sender and recipient are the same Gmail address.

### FastAPI Cloud (deployment)
The app is deployed on FastAPI Cloud, with backend and frontend served from a single app via `app.frontend()` — one deployment target instead of two. `.fastapicloudignore` controls what the deploy excludes (it exists only to re-include `frontend/dist`, per the note above). The live demo runs at `cafe-inventory.fastapicloud.dev`.

### OpenWiki GitHub Action (documentation CI)
`.github/workflows/openwiki-update.yml` is a scheduled GitHub Action (monthly cron `0 6 1 * *`, plus `workflow_dispatch` for manual runs) that refreshes this wiki: it checks out the repo with full history (`fetch-depth: 0`, since OpenWiki reads history to determine what changed), installs `openwiki@0.7.1` globally via npm, runs `openwiki code --update --print` using an OpenRouter model (`z-ai/glm-5.3-flash` via `OPENROUTER_API_KEY`), and opens a pull request from the `openwiki/update` branch (via `peter-evans/create-pull-request`, authenticated with the `OPENWIKI_PAT` secret) covering `openwiki/`, `AGENTS.md`, `CLAUDE.md`, and the workflow file itself. The `OPENWIKI_PAT` and `OPENROUTER_API_KEY` secrets are the repo's only credentials for this integration.

## Repository docs

- `README.md` — product summary, the FIFO/expiry-batch explanation, low-stock alerting description, local run instructions, and tech stack.
- `AGENTS.md` — OpenWiki agent instructions for the repo (source is authoritative; do not hand-edit generated wiki unless explicitly asked).
- `CLAUDE.md` — pointer to `AGENTS.md`.

## Notes for maintainers

The integration/config contract is small: `DATABASE_URL` (required, Postgres), `GMAIL_ADDRESS` + `GMAIL_PASSWORD` (only for the alert script), `OPENWIKI_PAT` + `OPENROUTER_API_KEY` (only for the doc-update workflow), and the committed `frontend/dist` artifact. Adding a report means one SQL endpoint in `main.py` plus one `REPORTS` entry in `Reports.jsx`; adding a route means extending the table above. Prefer adding a focused wiki page over expanding this file into a file inventory when new domains appear.
