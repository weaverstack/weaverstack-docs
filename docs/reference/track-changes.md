---
meta_title: Tracking changes on Fabric tables | Weaver docs
description: How and why Weaver detects and tracks row changes in Lakehouse and Warehouse Tables, using Comparison columns, Comparison exclusions and Track changes.
social_title: Tracking changes on Fabric tables
image_alt: Weaver logo.
schema_type: TechArticle
---

# Tracking changes

Every keyed Table in Weaver detects whether a row actually changed before writing it, and can optionally keep the rows a load replaces or removes. Three Table metadata keys control that behaviour:

- **`Comparison columns`** and **`Comparison exclusions`** control *which columns decide whether a matched row changed*.
- **`Track changes: true`** controls *whether replaced and removed rows are kept* beside current rows instead of overwritten or deleted in place.

An excerpt of a Table header using two of them:

```yaml
Table ID: Parcel.LiveStatus
Primary key: Parcel ID
Comparison exclusions: Source extract time
Track changes: true
```

## Why Weaver detects changes by row signature

A naive load either overwrites every matched row on every run or forces each SQL query to hand-write null-safe comparisons across dozens of columns. Overwriting unchanged rows rewrites Delta files unnecessarily, advances every row's update timestamp, and causes every downstream incremental consumer to reprocess the entire table even when nothing changed.

For every keyed loadable Table, Weaver maintains a managed row signature computed over its comparison columns:

- If a staged row's key matches a current row and its signature is identical, **nothing is written** and the row's audit timestamps stay where they are.
- If the signature differs, the row is an **update**: every non-key business column is written and the update timestamp advances to the load's UTC instant.
- If the key is absent from the target, the row is an **insert**.

Because unchanged rows keep their existing `Row update datetime` / `row_update_datetime`, downstream [incremental loads](incremental-loading.md) read only genuine changes.

## Controlling what counts as a change

By default, Weaver compares every business column outside the `Primary key` (managed audit, identity and signature columns are never compared). Two mutually exclusive Table headers let you narrow that set:

| Header | Accepted value | Effect |
| --- | --- | --- |
| `Comparison columns` | Comma-separated column set | Compares **only** the named non-key columns. |
| `Comparison exclusions` | Comma-separated column set | Compares every non-key business column **except** the named columns. |

`Comparison exclusions` is the common choice for provenance columns—such as a source filename, batch ID or extraction timestamp—that change on every extract even when the business attributes did not:

```yaml
Primary key: Parcel ID
Comparison exclusions: Source file, Extract timestamp
```

- When **only an excluded column changes**, the signature matches, no update is written, and the row keeps its existing values (including the old value of the excluded column) and its existing update timestamp.
- When **any compared column changes**, the whole row updates, so excluded columns pick up their latest values too.
- Excluding every non-key column is valid; matched rows then never update, while inserts and deletes still apply.

Neither header may include a `Primary key` column, and a Table may declare at most one of the two.

## Keeping replaced and removed rows (`Track changes`)

By default, an update overwrites the stored row in place and a delete removes it. That works for current-state tables, until you need one of two things:

- an [incremental consumer](incremental-loading.md) that needs to know which keys were removed or replaced since its bookmark; or
- visibility into how rows changed from load to load without building and maintaining separate history tables.

Declaring `Track changes: true` on a keyed Lakehouse or Warehouse Table makes each Load keep replaced and removed rows in the same Table as **ended rows**, beside the **current rows**. It requires `Primary key` and `Has load procedure: true`.

**Ended rows are transient.** A tracked Table is not permanent archive storage: `weaver load --reload` deletes every row (ended rows included) before loading, and rebuilding the Table drops it and starts empty. Neither asks for extra confirmation about losing ended rows. Protecting data from being dropped on a Build requires `Prohibit rebuild: true` — see [Protecting data](../lakehouse/protecting-data.md).

### Current rows and ended rows

Weaver adds no extra column for tracking. It uses the managed delete-datetime column every Table already carries (`row_delete_datetime` in a Lakehouse, `Row delete datetime` in a Warehouse):

- **Current rows** carry Weaver's live sentinel: `9999-12-31 23:59:59.999999`.
- **Ended rows** carry the UTC instant of the load that replaced or removed them.

| Business key | Untracked Table | Tracked Table |
| --- | --- | --- |
| New | Insert | Insert |
| Changed | Overwrite in place | End the current row, insert the new row |
| Removed (absent from a full load, or named by an incremental delete claim) | Delete | End the current row |
| Unchanged | Nothing | Nothing |

How classification, timestamps and commits behave:

- **Classification compares against current rows only.** Row-signature change detection, incremental delete claims, unique-key checks and stability row counts all evaluate only the current rows.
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

- **Primary key:** Because ended and current rows share the same business key, a tracked Table's Warehouse primary-key constraint and `_.KeyDictionary` row append the update datetime (`Row update datetime` / `row_update_datetime`) to the declared primary key. `_.TableDictionary` continues to record the declared business primary key.
- **Default clustering:** When a tracked Table omits `Cluster by`, Weaver clusters it by its delete datetime (`row_delete_datetime` in a Lakehouse, `Row delete datetime` in a Warehouse) so queries filtering to current rows or recent ends read fewer files. Declare an explicit `Cluster by` to choose other columns, or declare an empty `Cluster by:` to leave the Table unclustered.

## Changing these settings on an existing Table

`Comparison columns`, `Comparison exclusions` and `Track changes` are all part of a Table's definition: on an ordinary Table without rebuild protection, changing any of them rebuilds the Table empty, and the next Load refills it.

On a Table whose data Build keeps (`Prohibit rebuild: true` or `--no-rebuild`):

- **Changing `Comparison columns` or `Comparison exclusions`** updates the load code in place while keeping existing rows. Because the row signature is now computed over a different column set, the first Load after the change re-signs every existing row (counting as updates). On a tracked Table, that ends each current row and inserts a replacement row. If re-signing breaches the Table's update stability threshold, pass `--ignore-stability-threshold` on that one Load.
- **Switching `Track changes` on** works in place without losing rows. Every existing row is already a current row, so Build does not rewrite the Table; it updates the load code, moves the `Primary key` row in `_.KeyDictionary` to the tracked key, and sets the Table to load. On the next Load, a Warehouse Table takes the tracked primary-key constraint (and default clustering if `Cluster by` was omitted), and a Lakehouse Table applies its clustering. Only rows that subsequently change or disappear become ended rows.
- **Switching `Track changes` off** is refused before any work starts, because existing ended rows would be compared alongside current rows on the next untracked load. Use `--rebuild` to reset the Table.

See [Table reference](weaver-documents/table.md) for metadata syntax, [Schemas, keys and managed columns](weaver-documents/schemas-keys-and-columns.md) for managed column details, [Load behaviour](operation-behaviour/load.md) for key and clustering reconciliation, and [Incremental loading](incremental-loading.md) for bookmarks and audit timestamps.

## Further reading

- [Tracking changes](https://principlesofdataengineering.org/docs/efficient-stable-pipeline/tracking-changes/) in *Principles of Data Engineering* — the platform-independent design behind row-level change detection and history.
