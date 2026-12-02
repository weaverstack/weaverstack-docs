# `weaver unbind`

Unbind removes the catalogue's claims for named physical items without changing their definitions, data, refresh state, connections or existence in Fabric. It requires a catalogue. Use it to stop managing an item, including a Report, or to forget an item already removed outside Weaver.

The arguments are physical targets, not logical project items. For `Report/Parcel: Parcel_Report_Dev` in configuration, name `Report/Parcel_Report_Dev`.

```bash
weaver unbind Report/Parcel_Report_Dev --dry-run --workspace-config workspace-dev.yml
weaver unbind Report/Parcel_Report_Dev --workspace-config workspace-dev.yml
```

The settled plan, in the [shared dry-run frame](../cli.md#dry-runs), shows each item as logical → physical and whether it is still in Fabric. The item's rows in the catalogue, its load progress and its load and test status are dropped as definition only. The item and its data are kept but no longer declared, and its history is kept too, with the number of Log entries and load statistics `--prune-log` would remove:

```text
Unbind plan (dry run) — Workspace Parcel Development

Lakehouse/Landing → Landing_Dev (still in Fabric)
  Drop, definition only
    its rows in Warehouse/Catalogue
    1 load progress record, the next load starts from scratch
    1 load status
  Keep
    the Lakehouse and all its data; it is no longer declared
    2 log entries, --prune-log removes them
    1 load statistic, --prune-log removes them

Only rows in Warehouse/Catalogue change; the items themselves are not touched.

Run weaver unbind without --dry-run to unbind these items; --yes skips the confirmation for an item still in Fabric.
Nothing was changed.
--json gives every action.
```

With `--prune-log`, the history moves under **Drop, data lost**. Unbind removes the items' current runtime state in `_.Bookmark`, `_.LoadStatus` and `_.TestStatus` and keeps their `_.Log` and `_.LoadStatistic` history; `--prune-log` removes that history too. `--json` reports the counts as `runtime_rows` and the choice as `prune_log`. Review it and confirm if correct; decline otherwise. Confirmation is required when any selected target still exists. Removing only claims for absent targets needs no confirmation. `--non-interactive` disables prompts; `--yes` supplies authorisation. A dry run changes nothing.

The catalogue itself cannot be unbound. An unclaimed target is an error. Claim removal does not make a later Build adopt the retained physical definition or data.

See [Unbind behaviour](../operation-behaviour/unbind.md) and [Wipe](wipe.md) for physical emptying rather than claim removal.

<!-- BEGIN GENERATED CLI -->

## Synopsis

```text
weaver unbind [-h] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] [--catalogue CATALOGUE] [--prune-log] [--dry-run] [--yes] [--json] [--non-interactive] TARGET [TARGET ...]
```

## Positional arguments

`TARGET`
: Physical items to unbind: Lakehouse/Name, Warehouse/Name, SemanticModel/Name or Report/Name.

## Options

`-h, --help`
: show this help message and exit

`--workspace WORKSPACE`
: Fabric Workspace name.

`--workspace-config WORKSPACE_CONFIG`
: Workspace configuration file.

`--catalogue CATALOGUE`
: Where the Weaver catalogue lives, for example Warehouse/Weaver.

`--prune-log`
: Also remove the items' _.Log and _.LoadStatistic history.

`--dry-run`
: Show what this would unbind and the catalogue rows it would remove.

`--yes`
: Unbind items that still exist without asking.

`--json`
: Emit the result as JSON.

`--non-interactive`
: Do not read stdin, wait for a keypress or open browser sign-in. Missing authorisation or required input is an error.

<!-- END GENERATED CLI -->
