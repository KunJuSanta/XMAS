# X-MAS: Journal Medallion in 3 days

A five-minute-a-day beginner project. **Bronze = preserve**, **Silver = clean**, **Gold = answer a question**. The same journal entries become progressively more useful.

## Included
- `sample_journal.xlsx`: editable example spreadsheet (synthetic data).
- `sample_journal.csv`: upload-ready CSV of the same rows.
- `journal_medallion.ipynb`: PySpark notebook for Microsoft Fabric or Databricks.

## Spreadsheet columns
`event_id` unique immutable ID; `occurred_at` when it happened; `recorded_at` when you wrote it; `event_type` task/meeting/idea/decision/reflection; `domain` area of life; `description` short note; `outcome` completed/progressed/blocked/deferred/abandoned; `project` ongoing effort or none; `activity` category; `duration_minutes` optional numeric measure; `rating` optional 1–5 scale (1=low, 5=high); `source_note_link` optional private reference. All source values are strings at Bronze.

## Run in Fabric
1. Create a Lakehouse and attach it to a PySpark notebook.
2. Upload `sample_journal.csv` into Lakehouse **Files**.
3. Import/open `journal_medallion.ipynb`; set `SOURCE_CSV = "Files/sample_journal.csv"`.
4. Run cells top to bottom, one day's section at a time. Tables are created in the attached lakehouse.

## Run in Databricks
1. Use a PySpark notebook attached to a cluster/compute with Delta enabled and permission to create tables.
2. Upload CSV to a Unity Catalog Volume (or another Spark-readable location).
3. Set `SOURCE_CSV` to its `/Volumes/.../sample_journal.csv` path. Set `PREFIX` and current catalog/schema if needed so `saveAsTable` writes to a writable schema.
4. Run cells in order.

## Daily routine
1. Add a new journal row to Excel, with a **new event_id** and timestamps formatted `YYYY-MM-DD HH:MM`.
2. Save/export as CSV and replace the uploaded source CSV at the configured path.
3. Run the notebook again. Bronze skips existing IDs and appends new ones; Silver and Gold fully rebuild.
4. Verify `New rows appended`, table counts, and the chart. Rerunning unchanged input should append zero rows.

## Model and grain
Gold `fact_journal_event` has **one row per journal event** (grain). It contains event ID, timestamps, description, duration and rating plus keys. Gold dimensions: `dim_date`, `dim_domain`, `dim_project`, `dim_activity`, `dim_outcome`. The fact uses natural string keys for the small categorical dimensions and an event date key for the date dimension. Optional future dimensions: people, place, tags (tags may need a bridge table).

## Important boundaries
- Bronze keeps source columns as strings and adds `ingested_at`; this is an append-only **first-seen-by-ID** teaching pattern, not a complete raw change history. Existing IDs are skipped, even if their content changes.
- Silver filters invalid timestamps, negative durations, and ratings outside 1–5; investigate excluded records in Bronze. No sophisticated error quarantine is included.
- `overwrite` rebuilds Silver/Gold each run; appropriate for this tiny demo, not a universal production strategy.
- Sample entries are fictional. Do not publish private journal text or sensitive source links.
- The chart aggregates minutes by domain; it does not imply productivity or well-being scores.

## Sources
- Databricks medallion architecture: https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion
- Fabric notebook lakehouse loading: https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-notebook-load-data
- Databricks saveAsTable: https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/saveastable

Visual in this file was generated with Microsoft Copilot (carousel illustrations in companion deck).
