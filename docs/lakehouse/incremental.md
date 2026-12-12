# Incremental load via bookmarks

Once a carrier feed changes, reprocessing every file is not always necessary. A Folder records which files changed, and an incremental Table uses its own bookmark to read the changes since its last clean Load. This example follows an updated file and a removed file through to a Table update and an explicit deletion, without rebuilding the pipeline.

This page starts from the working [Landing project](tests.md) (`Events`, `Event`, `CurrentStatus` and their validations) and adds a separate `Parcel.StatusFiles` Folder and incremental `Parcel.LiveStatus` Table alongside them.

## Let the consumer remember its progress

The bookmark belongs to the consumer, not the source. It is the UTC instant immediately before that consumer's last clean Load began. Two Tables reading the same Folder therefore track their own progress independently; loading one does not advance the other's bookmark. A clean run with zero changes still advances the bookmark; a failed or rejected run does not.

A Table reading a Folder fetches its own bookmark and asks the Folder what changed after it:

```python
changed = source.files_since(self.bookmark())  # files inserted or updated after the bookmark
deleted = source.deleted_since(self.bookmark())  # paths deleted after the bookmark
```

`files_since()` returns the managed files whose latest event is after the bookmark, and `deleted_since()` returns the paths deleted after it. The full Table below calls `self.bookmark()` once and passes the result to both.

With `Incremental: true`, returned rows are treated as candidates to insert or update — omitting a row does not delete it from the target Table. This example also returns explicit primary-key delete rows built from removed filenames. See the [Table reference](../reference/weaver-documents/table.md#body-and-return-contract) for all supported return forms.

## Provision the external Lakehouse

The existing `workspace-config.yml`, catalogue, Landing target and published Environment are sufficient for the managed pipeline. The changing carrier data needs a separate source. In the Fabric portal, create a Lakehouse called **ParcelSourceArchive** in the same workspace. Do not add it to `targets`: Build owns the managed target and may prune undeclared co-located content; the external archive must remain outside that scope.

In the Fabric portal, open `ParcelSourceArchive`, create `Files/parcel-status`, and upload two CSV files with the contents below:

- `P-1001.csv`
- `P-1002.csv`

The complete uploaded files are:

```csv title="P-1001.csv"
Parcel ID,Status,Depot
P-1001,In transit,Central
```

```csv title="P-1002.csv"
Parcel ID,Status,Depot
P-1002,Delivered,South
```

Attach `ParcelSourceArchive` as the default Lakehouse of a **Fabric notebook** and verify the upload there:

```python
from pathlib import Path

source_root = Path("/lakehouse/default/Files/parcel-status")
assert source_root.is_dir(), f"Source directory not found: {source_root}"
assert sorted(path.name for path in source_root.glob("*.csv")) == [
    "P-1001.csv",
    "P-1002.csv",
]
```

This notebook path verifies the attached external Lakehouse only. The installed Folder code below reads the local Shortcut through Weaver's public `path()` interface.

## Declare the physical Folder Shortcut

Create `Lakehouse/Landing/shortcuts.py`:

```python
from weaver import Shortcut


Parcel__StatusSource = Shortcut(
    shortcut_type="folder",
    target_type="physical",
    target="Lakehouse/ParcelSourceArchive/Files/parcel-status",
)
```

The assignment name creates the local destination `Files/Parcel/StatusSource`. The physical target remains outside Weaver ownership and contributes no managed producer or project dependency edge.

## Declare the snapshot Folder

Create `Lakehouse/Landing/Files/Parcel__StatusFiles.py`:

```python
"""
Folder ID: Parcel.StatusFiles

Description: Current parcel status snapshots, one CSV file per parcel.

Lineage: A carrier snapshot represented by this example.

File key: "*.csv"

Incremental: false
"""

import shutil

from shortcuts import Parcel__StatusSource
from weaver import Folder


class Parcel__StatusFiles(Folder):
    def read(self):
        source_root = Parcel__StatusSource(self).path()
        if not source_root.is_dir():
            raise FileNotFoundError(
                f"Parcel status source directory not found: {source_root}"
            )

        staging = self.staging_folder()
        for source in sorted(source_root.glob("*.csv")):
            shutil.copy2(source, staging.path / source.name)
        # Weaver compares this snapshot with the managed Folder and records each
        # path's insert, update or delete time: the Folder's audit datetimes.
        return staging
```

The deployed `shortcuts` module supplies a Folder reader. Its `path()` method returns the resolved Lakehouse's mounted `pathlib.Path` for ordinary Python file access; `spark_path()` is a separate string interface for Spark and is not passed to `pathlib`.

The source existence check happens before Weaver issues or populates staging. An unavailable source raises `FileNotFoundError`. An existing but intentionally empty source directory passes the check and remains a valid complete snapshot. `Incremental: false` makes each successful Load a complete snapshot, so a source file that disappears is retired from the managed Folder. Weaver records inserted, updated, and deleted managed paths; byte-identical files are not updates.

## Declare the incremental Table

Create `Lakehouse/Landing/Tables/Parcel__LiveStatus.py`:

```python
"""
Table ID: Parcel.LiveStatus

Description: The latest status supplied for each parcel.

Lineage: Parcel status snapshots managed by Parcel.StatusFiles.

Primary key: Parcel ID

Incremental: true

Schema:
  Parcel ID: string
  Status: string
  Depot: string
"""

from Files.Parcel__StatusFiles import Parcel__StatusFiles
from weaver import Table


class Parcel__LiveStatus(Table):
    def read(self):
        source = Parcel__StatusFiles(self)
        # Bookmark: when this Table's last clean Load began (1900-01-01 before the first).
        bookmark = self.bookmark()
        # Audit datetimes: the Folder's insert/update and delete events after the bookmark.
        changed = source.files_since(bookmark)
        deleted = source.deleted_since(bookmark)

        staged = None
        if changed:
            root = source.spark_path()
            staged = (
                self.spark.read.option("header", True)
                .csv([f"{root}/{path.name}" for path in sorted(changed)])
                .select(*self.columns())
            )

        deletes = None
        if deleted:
            # A deleted file leaves no row, so its filename becomes the delete key.
            parcel_ids = [(path.stem,) for path in sorted(deleted)]
            deletes = self.spark.createDataFrame(parcel_ids, ["Parcel ID"])

        if staged is None and deletes is None:
            # Nothing after the bookmark: a no-op. The bookmark still advances.
            return None
        return staged, deletes
```

The Folder import establishes the managed dependency, so item-wide Load runs `Parcel.StatusFiles` before `Parcel.LiveStatus`. The physical Shortcut import in the Folder records an external boundary, not a managed producer.

The bookmark belongs to `Parcel.LiveStatus`, not to the source Folder. `files_since()` returns current managed files whose latest event is strictly after that boundary. `deleted_since()` returns paths whose latest event is a deletion after the boundary; those paths normally no longer exist. The code maps deleted filenames to the Table's declared `Parcel ID` key, making Folder deletions explicit Table delete claims.

## Establish the first boundary

New project files do not need another Environment publication. From the project root, check and install the additions:

```bash
weaver check
weaver build --item Lakehouse/Landing
```

After Build, attach `Landing` as the default Lakehouse of a **Fabric notebook** and verify the installed Shortcut before Load:

```python
from pathlib import Path

shortcut_root = Path("/lakehouse/default/Files/Parcel/StatusSource")
assert shortcut_root.is_dir(), f"Shortcut source not visible: {shortcut_root}"
assert sorted(path.name for path in shortcut_root.glob("*.csv")) == [
    "P-1001.csv",
    "P-1002.csv",
]
```

Then, from the project root, preview the first Load. The plan shows `Parcel.LiveStatus` waiting for `Parcel.StatusFiles`, the dependency taken from the Python import:

```bash
weaver load Lakehouse/Landing --dry-run
```

<!-- cli-capture: {"id": "72-lakehouse-incremental-preview", "title": "Load preview · the snapshot Folder before its Table"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load preview · the snapshot Folder before its Table">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load (dry run)

  Read catalogue                                                                                           3.8s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Plan the run                                                                                             0.0s
<span class="terminal-status-green">✓ Load (dry run)                                                                                           3.8s</span>

Load plan (dry run) — Workspace Parcel Development

Lakehouse/Landing → Landing
  Load
    2 folders
      Parcel.Events
      Parcel.StatusFiles
    3 tables
      Parcel.Event (after Parcel.Events)
      Parcel.CurrentStatus (after Parcel.Event)
      Parcel.LiveStatus (after Parcel.StatusFiles)

Totals
  Load      5

Run weaver load without --dry-run to apply this plan.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

Run it:

```bash
weaver load Lakehouse/Landing
```

<!-- cli-capture: {"id": "73-lakehouse-incremental-first-load", "title": "Load · first file snapshot"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · first file snapshot">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.7s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  39.7s
→   Load Lakehouse/Landing/Files/Parcel.Events
→   Load Lakehouse/Landing/Files/Parcel.StatusFiles
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.Events  (read 1, +0 ~0 -0 !0)                                      2.5s</span>
→   Load Lakehouse/Landing/Tables/Parcel.Event
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.StatusFiles  (read 2, +2 ~0 -0 !0)                                 3.2s</span>
→   Load Lakehouse/Landing/Tables/Parcel.LiveStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.LiveStatus  (read 2, +2 ~0 -0 !0)                                11.1s</span>
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.Event  (read 3, +0 ~0 -0 !0)                                     13.6s</span>
→   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus  (read 2, +0 ~0 -0 !0)                              7.3s</span>
  Execute                                                                                                 22.4s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Load                                                                                                    1m14s</span>

<span class="terminal-status-green">load succeeded: Lakehouse/Landing</span>

Load summary
<span class="terminal-status-green">    5 succeeded</span>
    0 failed
  Rows
    read                   7
    inserted               2
    updated                0
    deleted                0
    rejected               0
  Files
    read                   3
    inserted               2
    updated                0
    deleted                0
    rejected               0

  Workflow: 460d9ada595c4d0382da8b62beeeacc6
</code></pre>
</figure>
<!-- /cli-capture -->

The Folder published both files and the Table inserted both rows. The new Table bookmark marks the instant immediately before that read began.

In the same notebook, inspect the managed Table:

```python
spark.sql("SELECT `Parcel ID`, Status, Depot FROM Parcel.LiveStatus ORDER BY `Parcel ID`").show(truncate=False)
```

It should contain `P-1001` as `In transit` at `Central` and `P-1002` as `Delivered` at `South`. The managed Folder should contain both CSV files.

In a **SQL query connected to Catalogue**, record the Table's first successful boundary:

```sql
-- This Table's bookmark: when its last clean Load began.
select [Bookmark datetime]
from [_].[Bookmark]
where [Item type] = N'Lakehouse'
  and [Item name] = N'Landing'
  and [Schema name] = N'Tables/Parcel'
  and [Object name] = N'LiveStatus';
```

## Change source data, then Load without Build

Do not edit either Weaver document. In a **Fabric notebook with `ParcelSourceArchive` attached as its default Lakehouse**, replace `P-1001.csv` and delete `P-1002.csv`:

```python
from pathlib import Path

source_root = Path("/lakehouse/default/Files/parcel-status")
assert source_root.is_dir(), f"Source directory not found: {source_root}"
(source_root / "P-1001.csv").write_text(
    "Parcel ID,Status,Depot\nP-1001,Delivered,Central\n",
    encoding="utf-8",
)
(source_root / "P-1002.csv").unlink()

assert sorted(path.name for path in source_root.glob("*.csv")) == ["P-1001.csv"]
```

From the project root, run Load against the already installed definitions:

```bash
weaver load Lakehouse/Landing --dry-run
weaver load Lakehouse/Landing
```

<!-- cli-capture: {"id": "75-lakehouse-changed-load", "title": "Load · one changed file and one deletion"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · one changed file and one deletion">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.1s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  32.3s
→   Load Lakehouse/Landing/Files/Parcel.Events
→   Load Lakehouse/Landing/Files/Parcel.StatusFiles
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.Events  (read 1, +0 ~0 -0 !0)                                      2.4s</span>
→   Load Lakehouse/Landing/Tables/Parcel.Event
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.StatusFiles  (read 1, +0 ~1 -1 !0)                                 3.0s</span>
→   Load Lakehouse/Landing/Tables/Parcel.LiveStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.Event  (read 3, +0 ~0 -0 !0)                                     15.9s</span>
→   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus  (read 2, +0 ~0 -0 !0)                             12.1s</span>
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.LiveStatus  (read 1, +0 ~1 -1 !0)                                34.1s</span>
  Execute                                                                                                 36.5s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Load                                                                                                    1m19s</span>

<span class="terminal-status-green">load succeeded: Lakehouse/Landing</span>

Load summary
<span class="terminal-status-green">    5 succeeded</span>
    0 failed
  Rows
    read                   6
    inserted               0
    updated                1
    deleted                1
    rejected               0
  Files
    read                   2
    inserted               0
    updated                1
    deleted                1
    rejected               0

  Workflow: 54e9bcb508ec4e75902d5eed5827f3f5
</code></pre>
</figure>
<!-- /cli-capture -->

The Folder and Table each report `~1 -1`: one update and one deletion at each stage. The aggregate summary counts both stages, not just the final business rows.

There is no Build between these Loads: only source data changed. The Table read both events after its previous clean boundary, updated `P-1001`, and deleted `P-1002` by primary key.

Inspect three results:

- `Files/Parcel/StatusFiles` contains the current `P-1001.csv` and no `P-1002.csv`;
- `Parcel.LiveStatus` contains one `P-1001` row with status `Delivered`; and
- the latest Load activity reports the Folder changes and the Table's updated and deleted rows.

Run Load once more without changing the source:

```bash
weaver load Lakehouse/Landing
```

<!-- cli-capture: {"id": "76-lakehouse-noop-load", "title": "Load · unchanged source"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · unchanged source">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.5s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  35.4s
→   Load Lakehouse/Landing/Files/Parcel.Events
→   Load Lakehouse/Landing/Files/Parcel.StatusFiles
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.Events  (read 1, +0 ~0 -0 !0)                                      2.0s</span>
→   Load Lakehouse/Landing/Tables/Parcel.Event
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.StatusFiles  (read 1, +0 ~0 -0 !0)                                 2.1s</span>
→   Load Lakehouse/Landing/Tables/Parcel.LiveStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.LiveStatus  (read 0, +0 ~0 -0 !0)                                 0.1s</span>
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.Event  (read 3, +0 ~0 -0 !0)                                     12.4s</span>
→   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus  (read 2, +0 ~0 -0 !0)                              7.2s</span>
  Execute                                                                                                 20.4s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Load                                                                                                    1m06s</span>

<span class="terminal-status-green">load succeeded: Lakehouse/Landing</span>

Load summary
<span class="terminal-status-green">    5 succeeded</span>
    0 failed
  Rows
    read                   5
    inserted               0
    updated                0
    deleted                0
    rejected               0
  Files
    read                   2
    inserted               0
    updated                0
    deleted                0
    rejected               0

  Workflow: bf0d0a7688164f8eac9514f53189a63f
</code></pre>
</figure>
<!-- /cli-capture -->

The Table read zero rows and made no changes. Its clean `return None` still advanced the consumer bookmark; the target retained only `P-1001`, now `Delivered`.

## Build only when the declaration changes

In the runs above, only the source files changed, so Load ran without another Build. When you edit a Folder or Table file itself, Check and Build install the new version and, by default, reset that object's Load state and bookmark to the initial timestamp, so the next Load reads all available history. A Table or Folder declared `Prohibit rebuild: true`, or named with `--no-rebuild`, keeps its data and bookmark and is set to load instead; see [Protecting data](protecting-data.md). Catching up after a Build uses `weaver load Lakehouse/Landing --stale`.

For more on how Shortcuts connect to managed or external data, see [Shortcuts and existing data](shortcuts.md). To inspect recorded state and recover from failures, continue to [Catalogue and Health](../estate/catalogue-and-health/index.md) and [Recover failed work](../estate/recovery/index.md).

See [Incremental loading](../reference/incremental-loading.md) for other source patterns, and [Load behaviour](../reference/operation-behaviour/load.md), [Python authored objects](../reference/python/objects.md) and [Row auditing and operational history](../estate/catalogue-and-health/row-auditing.md) for the detailed rules.
