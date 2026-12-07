# Shortcuts and existing data

When data already lives in Fabric, you can expose it in your Lakehouse with a Shortcut instead of copying it into a new source Table. A physical Shortcut points to data managed outside Weaver; a logical Shortcut points to a Table or Folder owned by another Weaver item so its dependency stays tracked.

This page shows how to add a Shortcut to an external carrier archive alongside your existing `Landing` pipeline. If you want the full pipeline that snapshots those files and loads changes incrementally, see [Incremental load via bookmarks](incremental.md).

## Expose an external carrier archive

Start with an existing `ParcelSourceArchive` Lakehouse in the same workspace (outside your project's managed targets) containing a `Files/parcel-status` directory, and check that your account can read it before running Build. If you haven't already created `Lakehouse/Landing/shortcuts.py` during the incremental guide, create it now:

```python
from weaver import Shortcut


Parcel__StatusSource = Shortcut(
    shortcut_type="folder",
    target_type="physical",
    target="Lakehouse/ParcelSourceArchive/Files/parcel-status",
)
```

This creates the local Folder Shortcut `Files/Parcel/StatusSource`. Build manages the Shortcut itself while leaving the external archive untouched. Keep `ParcelSourceArchive` out of your managed targets in `workspace-config.yml`, because Build can prune undeclared objects inside managed items. Physical Shortcuts do not add an upstream dependency edge in Weaver's graph.

From the `parcel` project folder, check and build:

```bash
weaver check
weaver build --item Lakehouse/Landing
```

`weaver check` validates the declaration locally without calling Fabric. Build creates the Shortcut (Shortcuts have no Load step). In a Fabric notebook with the **Landing** Lakehouse attached as default, verify that the path and CSV files are visible:

```python
from pathlib import Path

shortcut_root = Path("/lakehouse/default/Files/Parcel/StatusSource")
assert shortcut_root.is_dir(), f"Shortcut source not visible: {shortcut_root}"
print(sorted(path.name for path in shortcut_root.glob("*.csv")))
```

This confirms that Fabric can actually reach the archive, which local Check cannot test. If the directory is unreachable, treat it as an error rather than an empty folder — the [incremental Folder example](incremental.md#declare-the-snapshot-folder) checks for this before staging anything.

Inside a Python Table or Folder's `read()` method, use the generated reader for the Shortcut:

```python
from shortcuts import Parcel__StatusSource

# Inside a Table or Folder read() method:
source_root = Parcel__StatusSource(self).path()
```

`path()` returns a mounted `pathlib.Path` for normal file I/O. `spark_path()` returns a string URI for Spark readers (don't pass it to `pathlib`). To point a physical Lakehouse Shortcut at another workspace, pass `workspace="Carrier Shared"`; without it, Weaver uses the configured workspace.

## Keep a managed source's logical identity

A logical Shortcut points to another Weaver-managed object by its logical name rather than its physical workspace and item name. In the [connected Operations project](../estate/connected-items/index.md), `Warehouse/Operations/shortcuts.yml` exposes Landing's `Parcel.Event` Table as a Warehouse View:

<!-- initialise:Warehouse/Operations/shortcuts.yml -->

```yaml
logical:
  Warehouse/Operations/Parcel.LakehouseEvent: Lakehouse/Landing/Tables/Parcel.Event
```
<!-- /initialise -->

This maps the local Warehouse View name to the Lakehouse Table already loaded in `Landing`. When you deploy the same project to another environment, the physical targets can change while this logical reference stays the same. Unlike a physical Shortcut, a logical Shortcut creates a cross-item dependency in the catalogue. Warehouse Shortcuts are implemented as Views and have no Load step of their own.

Cross-item connections are optional — see [Connect items and dependencies](../estate/connected-items/index.md) for the full setup, execution order and selection rules (selecting one item does not automatically include unselected upstream items in Build or Load), and [Workspace mappings](../estate/environments/index.md) for switching environments.

See the [Shortcut reference](../reference/weaver-documents/shortcut.md) for all Folder, Table, schema and View forms (Warehouse physical View Shortcuts are limited to the configured workspace and have no workspace override). To load this carrier archive into rows, continue with [Incremental load via bookmarks](incremental.md).
