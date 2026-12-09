# Build selection file

A build selection file writes down `--rebuild`, `--no-rebuild` and `--no-impact` instructions in YAML so you can test the exact same overrides in development and apply them in production. Review it in version control alongside your code change, verify it against your development workspace, and pass the same file when deploying to production.

It does not select Fabric items or targets; `--item` and `workspace-config.yml` still define the Build's item boundary.

## Passing the file

Pass the path with `--build-selection FILE` on the CLI or `build_selection=` in Python (which also accepts an already-loaded mapping):

```bash
weaver build --item Warehouse/Operations --build-selection build-selection.yml --dry-run
weaver build --item Warehouse/Operations --build-selection build-selection.yml
```

There is no default filename and Weaver never auto-discovers a build selection file. Its entries combine with any `--rebuild`, `--no-rebuild` and `--no-impact` flags on the same command line and apply in full every time the file is given.

In `--bundle-only` mode, Build resolves the directives and freezes the decisions into the bundle, so `weaver install` does not need the file.

## Document shape

The document must be a YAML mapping containing one or more of `rebuild`, `no_rebuild` and `no_impact`:

```yaml title="build-selection.yml"
rebuild:
  - Warehouse/Operations/Parcel.Archive
no_rebuild:
  - Parcel.StatusEvent
no_impact:
  - Parcel.StatusEvent
  - lib/dates.py
```

| Key | Required shape | Meaning |
| --- | --- | --- |
| `rebuild` | YAML list of strings | Drop and rebuild matched objects and impact their readers, even when unchanged or marked `Prohibit rebuild` (asks for confirmation unless `--yes` is passed). |
| `no_rebuild` | YAML list of strings | Keep matched objects' existing data, Delta history and Bookmark while updating procedures, modules, validations and metadata in place, and set them to load. |
| `no_impact` | YAML list of strings | Keep a changed or rebuilt object's own change from impacting its readers and preserve its Registry build date. Ignored when an ancestor's change reaches the object. |

## Name patterns

Each entry is a case-insensitive whole-name regular expression. Ordinary names like `Parcel.StatusEvent` and `lib/dates.py` match directly, and patterns such as `Parcel\..*` match a group of objects (escape `.` as `\.` if you need to restrict it to a literal dot):

- **Objects:** match the full logical identity (`Lakehouse/Landing/Tables/Parcel.Event`, `Warehouse/Operations/Parcel.StatusEvent`) or a shorter form (`Tables/Parcel.Event`, `Files/Parcel.Events`, `Parcel.StatusEvent`) where that names one object inside the selected items.
- **Python `lib/` helpers:** match by path within the item (`lib/dates.py`) or with the item (`Lakehouse/Landing/lib/dates.py`).

## Validation and refusals

Build validates the file and resolves every pattern before preflight, Spark start-up or Power BI item creation:

- Missing, unreadable or invalid YAML files fail.
- Any top-level key other than `rebuild`, `no_rebuild` and `no_impact` is refused.
- An empty file (no patterns across the three lists) is refused.
- Each key must be a YAML list of strings (a bare string, non-string entry, entry with surrounding spaces, invalid regex or duplicate entry in the same list is refused).
- A pattern matching nothing in the selected items, or a short name that matches several objects, is refused.
- Matching the same object in both `rebuild` and `no_rebuild` is refused as a contradiction.

Keep a `no_impact` entry in the file until a Build with it has succeeded. Once the Build succeeds and the target matches the repository, stop passing the file on later Builds.

See [Build behaviour](../operation-behaviour/build.md#directives) for the full decision table and in-place refusal rules, and [How incremental Build selection works](../../estate/selective-runs/build-selection.md) for common deployment recipes.
