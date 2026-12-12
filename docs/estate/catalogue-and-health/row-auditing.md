# Row auditing and operational history

Weaver records state at three different levels:

- managed columns describe the current lifecycle state of each stored row;
- current catalogue tables describe the latest state of an installed object; and
- history tables record settled Load and Test work across workflows.

Each level serves a different purpose: row audit columns tell you when a stored row last changed, current status tables tell you the latest state of each object, and history tables show every past run.

Catalogue timestamps and bookmarks use UTC. Each bookmark belongs to the consuming object rather than the source — if two tables read the same upstream table, each tracks its own progress independently.

## Row audit columns describe row lifecycle state

Weaver adds three managed audit timestamps to Tables: when a row was inserted, when it was last updated and its delete-lifecycle value. A current row carries Weaver's live sentinel (`9999-12-31 23:59:59.999999`) in the delete column. These columns sit outside the business schema you author, and you cannot use them as business columns.

In a Python Table, `dataframe()` returns business columns by default. Pass `row_audit_columns=True` to append the three audit columns, and `is_current=True` to filter a tracked Table to its current rows:

```python
current = Parcel__CurrentStatus(self).dataframe(row_audit_columns=True, is_current=True)
```

On an untracked Table (the default), replaced rows are overwritten and removed rows are deleted, so the audit columns describe only the rows currently in the Table. Declaring `Track changes: true` on a keyed Table keeps replaced and removed rows alongside current rows as ended rows with their delete timestamp set to the load's instant; ended rows remain transient (dropped on `--reload` or rebuild). See [Tracking changes](../../reference/track-changes.md) for how row-signature change detection and `Track changes: true` work together.

Weaver also maintains a row signature column for keyed comparisons, which `dataframe()` never returns. See [Schemas, keys and managed columns](../../reference/weaver-documents/schemas-keys-and-columns.md) for the details.

## Bookmarks are current cursor state

`_.Bookmark` holds the incremental cursor for each loadable object: the UTC timestamp immediately before its latest clean Load began. Before an object's first clean Load (or after a rebuild), it uses the initial timestamp (`1900-01-01`) so incremental queries ask for all available history.

A clean Load advances the bookmark, including an incremental no-op. A failure, rejected-row result, pruned or pending node, or static skip does not. The row is current state: a later clean Load replaces the boundary for that logical object rather than appending another bookmark.

A Table and Folder with the same `Schema.Object` name stay distinct because their identities include the Lakehouse area (`Tables` vs `Files`).

## Load and Test status answer “what is true now?”

`_.LoadStatus` holds the latest Load state for managed Tables, Folders and registered semantic-model refreshes. (Reports have installation and binding records, not data refreshes.) `_.TestStatus` holds the latest outcome for each installed Test or Assumption. Each new run replaces that object's current row.

Because a partial run updates only the objects it touches, current status rows can come from several different workflow IDs. Query these tables (or run Health) to see what is currently pending, up to date, failed, rejected, pruned or stale.

File-mode validation (`--file` or catalogue-free runs) does not update `_.TestStatus` or write Test history.

## `_.Log` and `_.LoadStatistic` answer “what happened?”

`_.Log` receives evidence for settled units of installed Load or Test work, including unsuccessful and pending outcomes recorded for an executed plan. A Load node pruned beneath a failure is never dispatched and records nothing, so its current state stays what its last load left. It is the broad history surface for reconstructing a run.

`_.LoadStatistic` records Load activity such as read, inserted, updated, deleted and rejected row counts, plus reload and static-skip distinctions. It exists only when Load work executed. A pending node can therefore have a Log row but no Load statistic; recording a row of zeroes would incorrectly imply that data work ran and moved nothing.

Both tables are history that Weaver never prunes on its own. `weaver unbind --prune-log` removes an unbound item's rows; for any other retention, read from them and archive the rows elsewhere.

## Correlate a run by workflow and object

Every orchestrated Load or installed Test run gets a workflow ID, and commands inside one Weaver workflow share the same ID.

Filter `_.Log` by workflow ID to see everything that happened in one run. For `_.LoadStatistic`, filter by both workflow ID and object identity — after a partial run, different objects' current statuses may point to different workflows:

```text
workflow A settled Parcel.StatusFiles
workflow B later settled Parcel.CurrentStatus
current estate = latest row for each object
history for workflow A = only work recorded under A
```

Health reads each object's current status together with the statistics for that status's workflow.

## Rebuild resets current state, not history

When Build rebuilds an object, it resets that object's current state while leaving unchanged objects alone:

- Rebuilding a Table or Folder resets its bookmark and `_.LoadStatus`.
- Rebuilding a Test or Assumption resets its `_.TestStatus`.

Historical rows in `_.Log` and `_.LoadStatistic` stay intact. An unchanged Lakehouse or Warehouse Build touches neither current state nor history. Selected semantic models always redeploy, while unchanged catalogue-backed Report-only Builds can skip work and catalogue-free builds always redeploy. Items outside the Build selection are never reset.

`--reload` resets the bookmark and Load status of each selected Table it reaches, empties the Table and reloads it from scratch. If the reload fails partway through, the previous bookmark and rows are not restored.

When a kept borrowed Table or Folder (`Prohibit rebuild: true` or `--no-rebuild`) is materialised by Build in a mirrored estate, Build copies its contents from the source and keeps its bookmark. Note that `Prohibit rebuild` applies to Build only (unless overridden with `--rebuild`) — Wipe, Unbind and re-mirroring follow their own reset rules (see [Operation behaviour](../../reference/operation-behaviour/index.md)).

## Mirror starts destination history at the boundary

Mirror copies installed declarations and current status into the destination catalogue, leaving `_.Log` and `_.LoadStatistic` empty in the destination so they record only runs performed there.

Because Mirror rebuilds the destination catalogue, any previous history in that destination catalogue is cleared while source history stays untouched in the source catalogue.

Borrowed objects keep taking their Load state and matching statistics from the source catalogue without copying those rows into destination history. Once an object is materialised locally, later Loads and Tests write to the destination catalogue as usual.

See [Catalogue schema](../../reference/catalogue-schema.md) for table and column definitions, and [Load](../../reference/operation-behaviour/load.md), [Test](../../reference/operation-behaviour/test.md) and [Mirror](../../reference/operation-behaviour/mirror.md) behaviour references for exact state transitions.
