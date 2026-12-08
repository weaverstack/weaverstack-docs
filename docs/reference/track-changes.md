---
meta_title: Track changes on Fabric tables | Weaver docs
description: Keep replaced and removed rows alongside current rows in a Lakehouse or Warehouse Table, read current and ended rows, and switch tracking on in place.
social_title: Track changes on Fabric tables
image_alt: Weaver logo.
schema_type: TechArticle
---

# Track changes

By default, loading a keyed Table overwrites changed rows and deletes removed rows. Declaring `Track changes: true` on a Lakehouse or Warehouse Table makes each Load keep replaced and removed rows in the Table as **ended rows**, beside the **current rows**.

```yaml
Table ID: Parcel.LiveStatus
Primary key: Parcel ID
Track changes: true
```

It solves two common problems without adding custom history tables or extra columns:

- an [incremental consumer](incremental-loading.md) can read which keys were changed or removed since its bookmark; and
- readers can inspect how a row changed from load to load.

**Ended rows are transient.** A tracked Table is not permanent archive storage: `weaver load --reload` deletes every row (ended rows included) before loading, and rebuilding the Table drops it and starts empty. Neither asks for extra confirmation about losing ended rows. Protecting data from being dropped on a Build requires `Prohibit rebuild: true` — see [Protecting data](../lakehouse/protecting-data.md).

## Current rows and ended rows

Weaver adds no extra column for tracking. It uses the managed delete-datetime column every Table already carries (`row_delete_datetime` in a Lakehouse, `Row delete datetime` in a Warehouse):

- **Current rows** carry Weaver's live sentinel: `9999-12-31 23:59:59.999999`.
- **Ended rows** carry the UTC instant of the load that replaced or removed them.

| Business key | Untracked Table | Tracked Table |
| --- | --- | --- |
| New | Insert | Insert |
| Changed | Overwrite in place | End the current row, insert the new row |
| Removed (absent from a full load, or named by an incremental delete claim) | Delete | End the current row |
| Unchanged | Nothing | Nothing |

Three details govern how timestamps and commits behave:

- **Classification compares against current rows only.** Change detection, incremental delete claims, unique-key checks and stability row counts all evaluate only the current rows.
- **One load instant.** Every row ended or inserted by a load takes that load's single UTC instant. A changed key's new row preserves the `Row insert datetime` of the row it replaced; a key returning after being removed takes the load's instant.
- **One atomic commit.** Lakehouse loads write in a single Delta `MERGE`; Warehouse loads write in one transaction. A refused or failed load leaves the Table unchanged, and an unchanged load writes nothing. Load statistics count business keys inserted, updated and removed.

## Reading a tracked Table

A tracked Table holds current and ended rows together. Any unfiltered read — a raw SQL query, a View, a Shortcut, a semantic model or a Mirror — returns **every row**. Readers choose what they want:

### Current rows only

In Python, pass `is_current=True` on a `Table` or a Table shortcut reader (on an untracked Table, `is_current=True` returns all rows):

```python
current = Parcel__LiveStatus(self).dataframe(is_current=True)
```

In Warehouse T-SQL, filter on the live sentinel:

```sql
select [Parcel ID], [Status], [Depot]
from [Parcel].[LiveStatus]
where [Row delete datetime] = cast('9999-12-31 23:59:59.999999' as datetime2(6));
```

In Spark SQL, filter on `row_delete_datetime`:

```sql
select `Parcel ID`, `Status`, `Depot`
from Parcel.LiveStatus
where row_delete_datetime = timestamp '9999-12-31 23:59:59.999999';
```

### Reading changes and deletes incrementally

Because removed rows stay in the Table with their delete datetime set to the load's instant, a downstream incremental consumer can pick up both updates and removals since its own bookmark:

```sql
-- Rows inserted or updated since the consumer's bookmark (current rows only)
select [Parcel ID], [Status], [Depot]
from [Parcel].[LiveStatus]
where [Row update datetime] > @bookmark_datetime
  and [Row delete datetime] = cast('9999-12-31 23:59:59.999999' as datetime2(6));

-- Keys removed since the consumer's bookmark (ended rows with no current row)
select distinct ended.[Parcel ID]
from [Parcel].[LiveStatus] as ended
where ended.[Row delete datetime] > @bookmark_datetime
  and ended.[Row delete datetime] < cast('9999-12-31 23:59:59.999999' as datetime2(6))
  and not exists (
      select 1
      from [Parcel].[LiveStatus] as cur
      where cur.[Parcel ID] = ended.[Parcel ID]
        and cur.[Row delete datetime] = cast('9999-12-31 23:59:59.999999' as datetime2(6))
  );
```

When a tracked source Table is reloaded or rebuilt, its ended rows are gone, so reload any incremental consumers that depend on them.

## Physical keys and default clustering

- **Primary key:** `Track changes: true` requires a `Primary key` and `Has load procedure: true`. Because ended and current rows share the same business key, the Warehouse primary-key constraint and `_.KeyDictionary` row append the update datetime (`Row update datetime` / `row_update_datetime`) to the declared primary key. `_.TableDictionary` continues to record the declared business primary key.
- **Default clustering:** When a tracked Table omits `Cluster by`, Weaver clusters it by its delete datetime (`row_delete_datetime` in a Lakehouse, `Row delete datetime` in a Warehouse) so queries filtering to current rows or recent ends read fewer files. Declare an explicit `Cluster by` to choose other columns, or declare an empty `Cluster by:` to leave the Table unclustered.

## Switching `Track changes` on or off on an existing Table

`Track changes` is part of the Table's definition: on an ordinary Table without rebuild protection, changing it rebuilds the Table empty and reloads it.

On a Table whose data Build keeps (`Prohibit rebuild: true` or `--no-rebuild`):

- **Switching it on** works in place without losing rows. Every existing row is already a current row, so Build does not rewrite the Table; it updates the load code, moves the `Primary key` row in `_.KeyDictionary` to the tracked key, and sets the Table to load. On the next Load, a Warehouse Table takes the tracked primary-key constraint (and default clustering if `Cluster by` was omitted), and a Lakehouse Table applies its clustering. Only rows that subsequently change or disappear become ended rows.
- **Switching it off** is refused before any work starts, because existing ended rows would be compared alongside current rows on the next untracked load. Use `--rebuild` to reset the Table.
- **Changing comparison columns on a kept tracked Table:** the first Load after a `Comparison columns` or `Comparison exclusions` change re-signs every current row, which ends each current row and inserts a replacement row. If that breaches the Table's update stability threshold, pass `--ignore-stability-threshold` on that one Load.

See [Table reference](weaver-documents/table.md) for metadata syntax, [Load behaviour](operation-behaviour/load.md) for key and clustering reconciliation, and [Incremental loading](incremental-loading.md) for bookmarks and audit timestamps.
