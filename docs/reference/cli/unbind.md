# `weaver unbind`

Unbind removes the catalogue's claims for named physical items without changing their definitions, data, refresh state, connections or existence in Fabric. It requires a catalogue. Use it to stop managing an item, including a Report, or to forget an item already removed outside Weaver.

The arguments are physical targets, not logical project items. For `Report/Parcel: Parcel_Report_Dev` in configuration, name `Report/Parcel_Report_Dev`.

```bash
weaver unbind Report/Parcel_Report_Dev --dry-run --workspace-config workspace-dev.yml
weaver unbind Report/Parcel_Report_Dev --workspace-config workspace-dev.yml
```

The settled plan, in the [shared dry-run frame](../cli.md#dry-runs), names each item, as logical → physical when the two names differ, and says whether it is still in Fabric. The item's rows in the catalogue are dropped as definition only, and its load progress and load and test status as run state. The item and its data are kept but no longer declared, and its history is kept too, with the number of Log entries and load statistics `--prune-log` would remove. This plan unbinds `OperationsDev`, the Warehouse of a [mirror](../../estate/mirror/index.md), after one of its Tables was built, loaded and tested there:

<!-- cli-capture: {"id": "209-unbind-dry-run", "title": "Unbind dry run · one Lakehouse"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Unbind dry run · one Lakehouse">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Read the installed estate

<span class="terminal-status-green">✓ Read the installed estate                                                                                3.6s</span>

Unbind plan (dry run) — Workspace Parcel Development

Warehouse/Operations → OperationsDev (still in Fabric)
  Drop, definition only
    its rows in Warehouse/CatalogueDev
  Drop, run state
    9 load progress records, the next load starts from scratch
    10 load statuses
    2 test statuses
  Keep
    the Warehouse and all its data; it is no longer declared
    3 log entries, --prune-log removes them
    1 load statistic, --prune-log removes them

Only rows in Warehouse/CatalogueDev change; the items themselves are not touched.

Run weaver unbind without --dry-run to unbind these items; --yes skips the confirmation for an item still in Fabric.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

With `--prune-log`, the history moves under **Drop, data lost**. Unbind removes the items' current runtime state in `_.Bookmark`, `_.LoadStatus` and `_.TestStatus` and, in a catalogue that has been a mirror, their `_.Mirror` rows. It keeps their `_.Log` and `_.LoadStatistic` history; `--prune-log` removes that history too. `--json` reports the counts as `runtime_rows` and the choice as `prune_log`. Review it and confirm if correct; decline otherwise. Confirmation is required when any selected target still exists. Removing only claims for absent targets needs no confirmation. `--non-interactive` disables prompts; `--yes` supplies authorisation. A dry run changes nothing.

Counting the catalogue's rows before and after the unbind shows what it removed. This query, run with [`weaver execute`](execute.md), counts the tables involved:

```sql title="claim_counts.sql"
select 'Installation' as [Table], count(*) as [Rows] from [_].[Installation]
union all select 'Mirror', count(*) from [_].[Mirror]
union all select 'LoadStatus', count(*) from [_].[LoadStatus]
union all select 'TestStatus', count(*) from [_].[TestStatus]
union all select 'Bookmark', count(*) from [_].[Bookmark]
union all select 'Log', count(*) from [_].[Log]
```

Before the unbind:

<!-- cli-capture: {"id": "208-unbind-claims-before", "title": "Execute · catalogue rows before the unbind"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Execute · catalogue rows before the unbind">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Execute

<span class="terminal-status-green">✓ Execute                                                                                                  2.6s</span>

Table         Rows
------------  ----
Installation  4
Mirror        10
LoadStatus    16
TestStatus    4
Bookmark      15
Log           3
(6 rows)
tsql on CatalogueDev in 2.6s
</code></pre>
</figure>
<!-- /cli-capture -->

After `weaver unbind Warehouse/OperationsDev --yes`:

<!-- cli-capture: {"id": "210-unbind-claims-after", "title": "Execute · catalogue rows after the unbind"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Execute · catalogue rows after the unbind">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Execute

<span class="terminal-status-green">✓ Execute                                                                                                  2.4s</span>

Table         Rows
------------  ----
Installation  3
Mirror        0
LoadStatus    6
TestStatus    2
Bookmark      6
Log           3
(6 rows)
tsql on CatalogueDev in 2.4s
</code></pre>
</figure>
<!-- /cli-capture -->

The Warehouse's installation is gone, and so are the Mirror rows that recorded what it borrowed. LoadStatus lost the 10 rows the plan counted, Bookmark the 9 and TestStatus the 2. The Log keeps its 3 rows, because `--prune-log` was not given.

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
