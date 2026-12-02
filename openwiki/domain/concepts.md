---
type: "Reference"
title: "Domain Concepts"
description: "Core data model (Variety, Product, Batch, StockMovement), tracking modes, the FEFO/expiry invariant, the movement ledger with direction/reason enums, and the raw-SQL reports surface in the inventory system."
tags: ["data-model", "inventory", "fifo", "tracking-modes", "movement-ledger", "reports"]
sources:
  - id: openwiki-source-49b284af4abdb5084d5b9d09
    resource: repo://frontend/src/App.jsx
  - id: openwiki-source-e828310cceb581a07cef2a85
    resource: repo://frontend/src/Reports.jsx
  - id: openwiki-source-833e692518af9eeaf8564cc6
    resource: repo://main.py
  - id: openwiki-source-47aa29ed50b918e91518a4a7
    resource: repo://models.py
  - id: openwiki-source-e0407a790bbcbedb69a6ca50
    resource: repo://schemas.py
  - id: openwiki-source-7ed2d9b3005cd559f37189d1
    resource: repo://scripts/low_stock.py
generated: { by: "openwiki/0.7.1", at: "2026-12-02T01:39:54.009Z" }
verified:
  - by: openwiki/0.7.1
    at: 2026-12-02T01:39:54.009Z
---

# Domain Concepts

<!-- openwiki: broken internal link [../workflows/scan-and-deduct.md] file "../workflows/scan-and-deduct.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The inventory system tracks stock across four SQLAlchemy entities defined in `models.py`: **Variety**, **Product**, **Batch**, and **StockMovement**. A variety declares how its stock is measured (by weight or by whole units); products are barcode-scannable items belonging to a variety; batches are delivery lots that carry expiry dates and remaining stock; and stock movements form an append-only **ledger** of every inventory change, tagged with a `Direction` and a `Reason`. The central business rule is a FEFO-by-expiry consumption invariant: stock is always taken from the earliest-expiring batch that has not yet expired, spilling over to later batches when the earliest is exhausted. A set of read-only **report endpoints** in `main.py` layer raw SQL over these tables for operational dashboards. See [Architecture Overview](../architecture/overview.md) and [Scan and Deduct workflow](../workflows/scan-and-deduct.md).

## Entity-relationship model

```mermaid
erDiagram
    varieties ||--o{ products : "classifies"
    varieties ||--o{ batches : "stocked as"
    products ||--o{ stock_movements : "records scan of"
    batches ||--o{ stock_movements : "attributed to"
    varieties {
        int id PK
        string name
        TrackingType tracking_type
    }
    products {
        string barcode PK
        int variety_id FK
        int package_size_grams
    }
    batches {
        int id PK
        int variety_id FK
        int grams_remaining
        int units_remaining
        date expiry_date
        datetime received_at
    }
    stock_movements {
        int id PK
        string barcode FK
        int batch_id FK
        Direction direction
        Reason reason
        int grams
        datetime timestamp
    }
```

*Every entity and attribute above is grounded in `models.py`; `barcode` and `batch_id` on `stock_movements` are both nullable because some ledger entries are not tied to a specific product row or a specific batch (manual deductions and the null-batch `stock_mismatch` movement).*

## Varieties

A **variety** (`Variety`) is the top-level inventory category. Its columns, from `models.py`:

- `id` — integer primary key.
- `name` — unique string name.
- `tracking_type` — `Enum(TrackingType)`, either `WEIGHT` or `UNITS`.

`tracking_type` is the key branch in the business logic. It determines both how the UI prompts for quantities and how the backend decrements stock. Every product and every batch belongs to exactly one variety, so the variety's `tracking_type` governs the whole deduction path for its products and batches.

## Products

A **product** (`Product`) is the barcode-scannable item sold at the counter. Its columns:

- `barcode` — string **primary key** (the barcode is the identity of the product).
- `variety_id` — `ForeignKey("varieties.id")`, linking the product to its variety and its tracking mode.
- `package_size_grams` — nullable integer; required for weight-tracked products because a scan consumes exactly this many grams (scanning a weight product without it returns HTTP 400).

Scanning is barcode-driven: the system looks up the product by `barcode`, resolves the associated `variety`, and uses `variety.tracking_type` to decide how stock is consumed (`scan_barcode` in `main.py`).

## Batches

A **batch** (`Batch`) is a delivery lot with its own expiry date. Its columns:

- `id` — integer primary key.
- `variety_id` — `ForeignKey("varieties.id")`.
- `grams_remaining` — nullable; used by weight-tracked varieties.
- `units_remaining` — nullable; used by unit-tracked varieties.
- `expiry_date` — `Date`, the value that drives FEFO ordering.
- `received_at` — `DateTime(timezone=True)`, defaults to the current UTC time and is kept for audit/history. Note this is a `Batch` column; the movement ledger's timestamp column is named `timestamp` (see below).

Weight-tracked batches use `grams_remaining`; unit-tracked batches use `units_remaining`. Batches are **not** interchangeable across varieties — each batch is scoped to a `variety_id`, and stock consumption is computed per-variety.

## Stock movements — the ledger

A **stock movement** (`StockMovement`) is the append-only audit log of inventory change. Its columns, from `models.py`:

- `id` — integer primary key.
- `barcode` — `ForeignKey("products.barcode")`, **nullable**; set for product scans, `None` for manual deductions, batch restocks, discards, and corrections.
- `batch_id` — `ForeignKey("batches.id")`, **nullable**; set whenever the movement can be attributed to a specific batch, `None` for the unattributable shortfall part of a `stock_mismatch` scan.
- `direction` — `Enum(Direction)`: `IN` for stock entering or being added back, `OUT` for stock leaving.
- `reason` — `Enum(Reason, native_enum=False)`, **not nullable**: `SALE`, `RESTOCK`, `CORRECTION`, or `EXPIRED`.
- `grams` — integer; see the `grams` overload note below.
- `timestamp` — `DateTime(timezone=True)`, defaults to current UTC time (the same default pattern as `Batch.received_at`).

No code ever updates or deletes movements: consumers (`/reports/last7`, `/reports/waste`, `scripts/low_stock.py`) read the ledger; writers only ever insert rows.

### Direction and reason lifecycle

| Producer | Direction | Reason | barcode | batch_id |
| --- | --- | --- | --- | --- |
| `create_batch` (restock) | `IN` | `RESTOCK` | `None` | new batch id |
| `scan_barcode` (sale) | `OUT` | `SALE` | scanned barcode | batch drawn from |
| `manual_deduct` (`/deduct`) | `OUT` | `SALE` | `None` | batch drawn from |
| `correct` (count up) | `IN` | `CORRECTION` | `None` | corrected batch |
| `correct` (count down) | `OUT` | `CORRECTION` | `None` | corrected batch |
| `discard` (write-off) | `OUT` | `EXPIRED` | `None` | discarded batch |

`Direction` therefore has more producers than the name suggests: `IN` is written by both `create_batch` and upward corrections, and `OUT` by scans, manual deductions, downward corrections, and expiry discards. The `Reason` column is what disambiguates them — e.g. the `/reports/waste` report filters `s.reason='EXPIRED'`, not on direction.

### The `timestamp` column

The ledger's timestamp column is named `timestamp` in the ORM (`models.py` line 51). Every consumer uses that name consistently: `scripts/low_stock.py` filters `StockMovement.timestamp >= now - 1 week`, and the `/reports/last7` SQL selects and orders on `s.timestamp`. (Do not confuse it with `Batch.received_at`, a separate column with the same default.) Renaming either column requires updating both consumers plus the last7 report in the same change.

### The `grams` column overload

The `grams` column is **not** a weight-only field. It is overloaded to carry whichever quantity dimension the variety uses:

- For **weight-tracked** items it stores gram amounts.
- For **unit-tracked** items it stores **unit counts**.

This is established in `main.py`:

- `create_batch` writes `grams = new_batch.grams_remaining` for weight batches, but `grams = new_batch.units_remaining` for unit batches — i.e. the restock `IN` movement stores the unit count in `grams`.
- `scan_barcode` records a unit scan as `grams=1` (one unit) for `Direction.OUT`.
- `manual_deduct`'s unit branch and `correct`/`discard` likewise store the unit quantity (or correction delta) in `grams`.

This coupling is relied on by `scripts/low_stock.py`, which sums `movement.grams` for `SALE` movements regardless of tracking type to estimate weekly consumption. Changing the semantics of the `grams` column would break that script's consumption calculation.

## Tracking modes

`TrackingType` (from `models.py`) has two members:

- `WEIGHT` (`"weight"`) — for bulk goods sold by weight (e.g. nuts, dried fruit). A scan/removal deducts a gram amount. A scanned product consumes its configured `package_size_grams`. The UI displays totals in grams.
- `UNITS` (`"units"`) — for packaged goods. A scan/removal deducts whole units (one per scan). The UI displays totals as units.

`Direction` (from `models.py`) has two members: `IN` (`"IN"`) and `OUT` (`"OUT"`).

### Enum-casing mismatch between ORM and raw SQL

The ORM serializes `TrackingType` by its member **value** (`"weight"`/`"units"`, which is what the Pydantic `VarietyOut`-based endpoints and the frontend's variety/batch data use, e.g. `App.jsx` and `DeductModal.jsx` compare against `"weight"`), while the raw-SQL report endpoints bypass the ORM and return the value as stored in the database — the enum **name** (`"WEIGHT"`/`"UNITS"`). `Reports.jsx` explicitly normalizes this: `isWeight(row)` does `String(row.tracking_type).toLowerCase() === "weight"`. No such mismatch exists for `Direction` or `Reason`, whose member names and values are identical (`IN`/`OUT`, `SALE`/`RESTOCK`/`CORRECTION`/`EXPIRED`), which is why the waste report can compare `s.reason='EXPIRED'` directly.

## FEFO / expiry semantics

FEFO is implemented as **"earliest expiry that has not passed first,"** not "oldest inserted first." Stock is consumed from the batch with the earliest `expiry_date` among those with `expiry_date >= date.today()`; if that batch cannot cover the full requested quantity, the remainder spills over to the next earliest batch, and so on.

This ordering is applied consistently in `main.py`:

- `scan_barcode` (weight path) and `manual_deduct` (weight and unit paths) query batches with `Batch.expiry_date >= date.today()` and `.order_by(Batch.expiry_date)`, then iterate, subtracting from each batch until the requested amount is exhausted.
- The unit scan path selects the single earliest-expiring batch with `units_remaining > 0` and `expiry_date >= today` and decrements it by one (a one-unit scan never needs to spill over).
- All consuming paths take `with_for_update()` row locks on the batches, so concurrent scans/deductions serialize rather than race on `grams_remaining`/`units_remaining`.

**Expired batches are excluded from sale but stay visible for discard.** They still appear in `/batches` and in the dashboard, where the frontend sorts them to the top with an "Expired" urgency level and shows a Discard button — but they are never selected by the consumption queries, and the frontend's per-variety total only sums batches with `expiry_date` today or later, mirroring the API rule that a batch is still sellable on its expiry day and discardable only after it.

This is the **central invariant** to preserve when changing the backend or the UI: batches must always be drained in `expiry_date` order, and never after expiry.

### Sale shortfall: the `stock_mismatch` movement

When a scan cannot be fully covered by on-file batches, `scan_barcode` still records the full package size as `OUT`/`SALE` movements: one per batch touched (each with that `batch_id`), plus one final movement with `batch_id=None` for the shortfall — the comment in `main.py` explains that the package physically left the shop, so the movements must add up to the full package size even when the data disagrees with the shelf. The endpoint returns `status: "stock_mismatch"` together with `stock_shortfall`; only full coverage returns `"completed"`. These null-batch movements are the ledger's explicit "something is wrong, someone has to look" signal — and because `scripts/low_stock.py` inner-joins movements to `Batch`, shortfall movements are (necessarily) invisible to its consumption estimate.

### Manual deduction and discard/correct semantics

- `manual_deduct` weight path deducts from batches in expiry order and always returns `"completed"`, even if the batches could not cover the full requested amount — it silently takes what exists (no shortfall movement is written).
- `manual_deduct` unit path, by contrast, tracks the unmet remainder and returns `"stock_mismatch"` when demand exceeded available units (without writing a null-batch movement — a deliberate asymmetry with the scan path).
- `discard` refuses a batch that is not yet expired (`expiry_date >= today` → 409) or already at zero, zeroes its remaining stock, and writes one `OUT`/`EXPIRED` movement with the discarded quantity.
- `correct` is a recount reconciliation: if the counted value exceeds the batch's remaining stock it writes an `IN`/`CORRECTION` movement for the difference; if lower, an `OUT`/`CORRECTION` movement; equal counts are rejected with 409, negative counts with 400.

## Pydantic validators

`ProductDeduct` and `BatchCreate` (in `schemas.py`) both enforce that at least one quantity field is supplied, using a Pydantic `model_validator(mode="after")`:

- `ProductDeduct.check_quantity` raises `ValueError("Πρέπει να δώσεις είτε grams είτε units")` when both `grams` and `units` are `None`. Note the Greek error message — `ProductDeduct` is the manual-deduction request body, so this validation surfaces to the API caller.
- `BatchCreate.check_quantity` raises `ValueError("Πρέπει να δώσεις είτε grams_remaining είτε units_remaining")` when both `grams_remaining` and `units_remaining` are `None`.

Both validators ensure the request specifies a quantity in the dimension appropriate to the variety's tracking mode.

## Report queries (raw SQL)

`main.py` exposes five read-only **report endpoints** that bypass the ORM and query the tables with raw SQL via `sqlalchemy.text()`: `/reports/fefo-next`, `/reports/last7`, `/reports/stock-per-variety`, `/reports/expired-with-stock`, and `/reports/waste`. None of these routes declares a `response_model`, and each returns the result of `db.execute(text(...)).mappings().all()` — a list of plain dict rows (`RowMapping`), not ORM objects or Pydantic models — so there is no response validation or serialization on these routes. The stock queries `coalesce(units_remaining, grams_remaining)` to treat the per-variety quantity column uniformly regardless of tracking mode. The frontend consumes all five in `Reports.jsx`.

### `/reports/fefo-next`

`getreports` computes the next batch to use under FEFO, per variety with stock on hand. The inner subquery selects, per variety, `min(b.expiry_date)` over batches where `expiry_date >= current_date` and remaining stock `> 0`. The outer query joins back to `batches` on that `min_expiry` to surface the actual remaining quantity for the earliest-expiring in-stock batch, ordered by `min_expiry` ascending. This mirrors the FEFO-by-expiry invariant used by the deduction paths.

### `/reports/last7`

`getlastseven` returns recent movement activity across the whole ledger. It reads `stock_movements` and resolves the variety name via two left-join paths — through the movement's `batch_id` to `batches` → `varieties`, and through its `barcode` to `products` → `varieties` — coalescing them as `coalesce(vb.name, vp.name)` so both batch-scoped and product-scoped movements get a name. It filters `s.timestamp > now() - interval '7 days'`, selects the name, timestamp, `reason`, `direction`, and `grams` (aliased as `stock`), ordered by `timestamp` descending.

### `/reports/stock-per-variety`

`getstockpervariety` aggregates current sellable stock by variety. It left-joins `varieties` to `batches` where `coalesce(b.units_remaining, b.grams_remaining) > 0` **and** `b.expiry_date >= current_date`, groups by variety, and selects `coalesce(sum(coalesce(units_remaining, grams_remaining)), 0)` as `remaining`, the count of active batches, and the variety's `tracking_type` (as the raw enum name — see the casing note), ordered by `remaining` descending. Varieties with no in-stock batches still appear (the left join) with `remaining = 0`, and expired stock is excluded from the sum.

### `/reports/expired-with-stock`

`expired` finds batches that are past expiry but still hold stock — the FEFO-violation cases awaiting write-off. It joins `varieties` to `batches` where `b.expiry_date < current_date` and `coalesce(b.units_remaining, b.grams_remaining) > 0`, selecting the variety name, tracking type, remaining stock, and `b.expiry_date as expired_at`, ordered by `expired_at` descending. These are exactly the batches the `discard` endpoint is willing to remove.

### `/reports/waste`

`wasted` quantifies discarded stock per variety. It joins `stock_movements` to `batches` (on `s.batch_id = b.id`) and `varieties`, filters `s.reason='EXPIRED'`, and sums `s.grams` as `thrown`, grouped by variety name and tracking type, ordered by `thrown` descending. Because it aggregates the ledger's `EXPIRED` movements, it only counts stock written off via the `discard` endpoint.

## Low-stock alerting (ledger consumer)

`scripts/low_stock.py` is a standalone scheduled job (run outside the request path; see the [Quickstart](../quickstart.md) and the README's cron guidance) that projects stock-outs from the ledger: it sums `movement.grams` for the last week of `SALE` movements per variety (joined through `batch_id`), sums each variety's remaining across all its batches by tracking type, projects `days_left = remaining × 7 / consumed`, and emails the owner (Gmail SMTP credentials from `GMAIL_ADDRESS`/`GMAIL_PASSWORD` env vars) for any variety projected to run out in under 5 days. Varieties with zero recent consumption are skipped rather than reported.
