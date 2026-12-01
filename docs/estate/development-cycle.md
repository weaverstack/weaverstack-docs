# The development cycle

Day-to-day development in Fabric means editing a query or Python module, testing the change against development data, updating downstream tables or models, and verifying that existing tests still pass.

This guide walks one small edit through that loop — checking your files locally, previewing the deployment, building, loading, testing and inspecting Health — to confirm both the fix and the downstream results that should stay unchanged:

```text
edit → check → Build preview → Build → Load → Test → Health → repeat
```

It starts from the [connected Landing and Operations project](connected-items/index.md) with `workspace-development.yml` (if you only have a Warehouse, use `--item Warehouse/Operations` with the [Warehouse project](../warehouse/tests.md); if your project also includes Power BI models and Reports, see [Include semantic models and Reports](#include-semantic-models-and-reports) below).

## Edit and iterate

Open `Lakehouse/Landing/Files/Parcel__Events.py`. In the `EVENTS` CSV constant, replace just this row:

```csv
P-1001,1,Accepted,North
```

with:

```csv
P-1001,1,Accepted,East
```

This fixes the first event's depot without changing its key or status. Because P-1001's later event is still `In transit` at `Central`, its current status should stay unchanged.

Check the project locally and preview what Build will change:

```bash
weaver check
weaver build --item Lakehouse/Landing --item Warehouse/Operations --dry-run --workspace-config workspace-development.yml
```

`weaver check` catches syntax and metadata errors locally without contacting Fabric. `weaver build --dry-run` compares your project against the existing targets and shows what will change or be removed without applying anything. (For a brand-new deployment, run a normal Build first, since previews expect existing targets.)

In the preview, look for `Parcel.Events` and its downstream objects in Landing, along with the connected definitions in Operations. If the preview shows unexpected removals or the wrong targets, fix your files or configuration before proceeding. Otherwise, build, catch up stale loads and tests, and check Health:

```bash
weaver build --item Lakehouse/Landing --item Warehouse/Operations --workspace-config workspace-development.yml
weaver load --stale --workspace-config workspace-development.yml
weaver test --stale --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

Inspect Landing's SQL analytics endpoint after Load:

```sql
select [Parcel ID], [Event sequence], [Status], [Depot]
from [Parcel].[Event]
where [Parcel ID] = 'P-1001'
order by [Event sequence];
```

You should see `Accepted / East` at sequence 1 and `In transit / Central` at sequence 2. Both Landing's `Parcel.CurrentStatus` and Operations' `Parcel.LakehouseCurrentStatus` should still show `In transit / Central` for P-1001, all four validations should pass, and Health should stay Green.

Build updates the changed definitions and affected downstream objects inside the selected items, marking rebuilt Tables and Folders as pending until they reload. `load --stale` runs only the objects that need loading while skipping unchanged Green ones. `test --stale` runs validations that are new, failed, or read tables touched by the load (drop `--stale` to run every validation), and Health pulls Build, Load and Test state together.

Because Load and catalogue-mode Test run what is installed in Fabric, a source-data change only needs Load, while editing a project file requires Build first. File-mode Test (`--file`) lets you run an edited validation directly from disk without updating catalogue history.

An item-wide Load is usually the easiest default because it follows the item's dependency graph automatically. Named Load (`--name`) runs only the matching objects, in dependency order, and adds nothing they read or feed unless you ask for upstream or downstream dependencies; see [Run part of an estate](selective-runs/index.md) for selective runs and previews. If a run fails partway through, completed work stays in place — see [Recover failed work](recovery/index.md).

## Include semantic models and Reports

If your project also includes the native `Parcel` model, its linked Report and `ParcelWarehouse` from [Connect a managed Fabric source](../semantic-models/managed-sources.md) (with their targets in `workspace-development.yml`, as shown in [workspace mappings](environments/index.md#a-model-and-report-variation)), build the data items first and the Power BI items in a second call:

```bash
weaver check
weaver build --item Lakehouse/Landing --item Warehouse/Operations --dry-run --workspace-config workspace-development.yml
weaver build --item Lakehouse/Landing --item Warehouse/Operations --workspace-config workspace-development.yml
weaver build --item PowerBI/Parcel --dry-run --workspace-config workspace-development.yml
weaver build --item PowerBI/Parcel --bind-data-sources --workspace-config workspace-development.yml
weaver load --stale --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

Once the models and Reports exist in the workspace, preview each Build before applying it. `--item PowerBI/Parcel` covers the native model, linked Report and source-backed models together, and `--bind-data-sources` binds to an existing SQL connection in Fabric (Weaver does not create credentials). Estate Load orders source loads before dependent model refreshes, and Test includes DAX validations. Reports are deployed by Build only — they have no Load or Test step (see [Deploy a native Report](../reports/deploy.md)).

## Optional: establish a mirrored development baseline

If you want to develop against existing data without copying and reloading every unchanged table, [Mirror](mirror/index.md) borrows existing source data into development targets. It requires existing destination items and empties the destination catalogue and selected targets when establishing the baseline, so run Mirror when you want a fresh baseline and use the normal Build/Load/Test loop for day-to-day edits.

When you want to run and inspect an already-built estate without making code edits, see [Run, test and inspect the estate](operate/index.md). See [How Weaver works](../getting-started/how-weaver-works/index.md) for how each operation fits together.
