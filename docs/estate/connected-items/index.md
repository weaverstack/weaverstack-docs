# Connect items and dependencies

A Warehouse query may need data that another part of the project already produces in a Lakehouse. A logical Shortcut gives that data a local name while retaining the producer's identity. Weaver uses the relationship to order installation and selected data work across the two items. This example connects the existing Landing pipeline to Operations without replacing either pipeline.

You need both items in the same `parcel` project. If you followed the Warehouse and Lakehouse tasks in order, you already have them: [adding Landing](../../lakehouse/python.md#create-the-project) also generated the Warehouse files below. Otherwise, add the item you are missing from inside `parcel`:

=== "Started with the Lakehouse"

    ```bash
    weaver initialise --workspace "Parcel Development" --project-folder . --warehouse Operations --example Parcel
    ```

=== "Started with the Warehouse"

    ```bash
    weaver initialise --workspace "Parcel Development" --project-folder . --lakehouse Landing --example Parcel
    ```

    Then publish the Environment and Build Landing as in the [first Lakehouse task](../../lakehouse/python.md#check-build-and-load).

Initialise reads the existing bindings and keeps every file you already have. If you have authored a `shortcuts.yml`, such as the [incremental task's](../../warehouse/incremental.md) physical mapping, Initialise adds its logical mapping beside yours.

Operations keeps its own seeded `Parcel.StatusEvent` Table, CurrentStatus View and validations. The cross-item additions have distinct names. Open `Warehouse/Operations/shortcuts.yml`:

<!-- initialise:Warehouse/Operations/shortcuts.yml -->
```yaml
logical:
  Warehouse/Operations/Parcel.LakehouseEvent: Lakehouse/Landing/Tables/Parcel.Event
```
<!-- /initialise -->

The mapping reads from destination to source. Build presents Landing’s Event Table through the logical `Parcel.LakehouseEvent` Shortcut View. This does not replace StatusEvent.

Open `Warehouse/Operations/Parcel.LakehouseCurrentStatus.sql` to see the additional loadable Table:

<!-- initialise:Warehouse/Operations/Parcel.LakehouseCurrentStatus.sql -->
```sql
/*
Table ID: Parcel.LakehouseCurrentStatus

Primary key: Parcel ID

Schema:
  Parcel ID: varchar(20)
  Status: varchar(30)
  Depot: varchar(50)

Description: The latest recorded status for each parcel.

Lineage: Parcel status events ordered by event sequence.
*/
with ranked as (
    select [Parcel ID]
         , [Status]
         , [Depot]
         , row_number() over (
               partition by [Parcel ID]
               order by [Event sequence] desc
           ) as [Event rank]
    from [Parcel].[LakehouseEvent]
)
select [Parcel ID]
     , [Status]
     , [Depot]
from ranked
where [Event rank] = 1;
```
<!-- /initialise -->

The SQL reference connects this new Table to Landing. Build orders the selected source and Shortcut; Load waits for the supported SQL-endpoint readiness boundary before the Warehouse reads the Lakehouse.

```bash
weaver check
weaver build --item Lakehouse/Landing --item Warehouse/Operations
```

<!-- cli-capture: {"id": "51-cross-item-build", "title": "Build · connect the two managed items"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · connect the two managed items">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing
  Warehouse/Operations


Build

  Check target occupancy                                                                                   0.0s
  Resolve semantic data sources                                                                            0.0s
  Read catalogue                                                                                           2.2s
    Read Warehouse/Operations inventory                                                                    0.6s
    Read Warehouse/Catalogue inventory                                                                     0.0s
    Read Lakehouse/Landing inventory  (35.6s waiting for Spark)                                           40.2s
  Read target inventories                                                                                 40.8s
  Resolve physical shortcut targets                                                                        0.1s
  Read semantic sources                                                                                    0.0s
  Prepare bundle                                                                                           0.1s

Install selection
  Lakehouse/Landing         up to date
  Warehouse/Operations
    new                     3
    selected for build      3

→   Warehouse/Catalogue · Reconcile runtime state before physical work · 1 action
<span class="terminal-status-green">✓   Warehouse/Catalogue · Reconcile runtime state before physical work · 1 action                          1.1s</span>
→   Warehouse/Operations · Creating shortcuts · 2 actions
<span class="terminal-status-green">✓   Warehouse/Operations · Creating shortcuts · 2 actions                                                  0.1s</span>
→   Warehouse/Operations · Building objects · 1 action
<span class="terminal-status-green">✓   Warehouse/Operations · Building objects · 1 action                                                     0.9s</span>
→   Warehouse/Operations · Installing load and test artefacts · 1 action
<span class="terminal-status-green">✓   Warehouse/Operations · Installing load and test artefacts · 1 action                                   0.1s</span>
→   Warehouse/Catalogue · Updating catalogue definitions · 1 action
<span class="terminal-status-green">✓   Warehouse/Catalogue · Updating catalogue definitions · 1 action                                        3.8s</span>
→   Warehouse/Catalogue · Finalising catalogue · 1 action
<span class="terminal-status-green">✓   Warehouse/Catalogue · Finalising catalogue · 1 action                                                  0.5s</span>
  Install                                                                                                  6.6s
<span class="terminal-status-green">✓ Build                                                                                                   52.3s</span>

Installation
<span class="terminal-status-green">    7 succeeded</span>
    0 failed
    0 skipped
  Report  [local-path]
  Bundle  85cee7ea0560f535fd1f2fdd2412d25f01efa8c39c11a4c5d785951a2a78a2ab
</code></pre>
</figure>
<!-- /cli-capture -->

```bash
weaver load Lakehouse/Landing Warehouse/Operations
```

<!-- cli-capture: {"id": "52-cross-item-load", "title": "Load · Lakehouse producer and Warehouse consumer"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · Lakehouse producer and Warehouse consumer">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.3s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing
  Warehouse/Operations

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  32.1s
→   Load Lakehouse/Landing/Files/Parcel.Events
→   Load Lakehouse/Landing/Files/Parcel.StatusFiles
→   Load Warehouse/Operations/Parcel.LiveStatus
→   Load Warehouse/Operations/Parcel.StatusEvent
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.Events  (read 1, +0 ~0 -0 !0)                                      3.0s</span>
→   Load Lakehouse/Landing/Tables/Parcel.Event
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.StatusFiles  (read 1, +0 ~0 -0 !0)                                 3.0s</span>
→   Load Lakehouse/Landing/Tables/Parcel.LiveStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.LiveStatus  (read 0, +0 ~0 -0 !0)                                 0.2s</span>
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.LiveStatus  (read 0, +0 ~0 -0 !0)                                     3.2s</span>
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.StatusEvent  (read 3, +0 ~0 -0 !0)                                    5.2s</span>
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.Event  (read 3, +0 ~0 -0 !0)                                     11.9s</span>
→   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus
→   Refresh Lakehouse/Landing SQL endpoint
<span class="terminal-status-green">✓   Refresh Lakehouse/Landing SQL endpoint                                                                 0.8s</span>
→   Load Warehouse/Operations/Parcel.LakehouseCurrentStatus
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.LakehouseCurrentStatus  (read 2, +2 ~0 -0 !0)                         2.6s</span>
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus  (read 2, +0 ~0 -0 !0)                              7.2s</span>
  Execute                                                                                                 19.9s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Load                                                                                                    1m02s</span>

<span class="terminal-status-green">load succeeded: Lakehouse/Landing, Warehouse/Operations</span>

Load summary
<span class="terminal-status-green">    8 succeeded</span>
    0 failed
  Rows
    read                  10
    inserted               2
    updated                0
    deleted                0
    rejected               0
  Files
    read                   2
    inserted               0
    updated                0
    deleted                0
    rejected               0

  Workflow: 87692b946cc44b78b566a3ded345eff8
</code></pre>
</figure>
<!-- /cli-capture -->

```bash
weaver health --item Lakehouse/Landing --item Warehouse/Operations
```

<!-- cli-capture: {"id": "53-cross-item-health", "title": "Health · loaded data needs current validations"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Health · loaded data needs current validations">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Health

  Read catalogue                                                                                           3.6s
  Check installed items                                                                                    0.1s
  Read installed objects                                                                                   1.5s
<span class="terminal-status-green">✓ Health                                                                                                   5.1s</span>

<span class="terminal-status-amber">Weaver Health  Amber</span>

<span class="terminal-status-green">Load    Green</span>
  Last load activity   0h 0m ago
<span class="terminal-status-green">  8 succeeded</span>

<span class="terminal-status-amber">Tests   Amber</span>
<span class="terminal-status-green">  4 succeeded</span>
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Parcel.CurrentStatusMatches</span>
<span class="terminal-status-green">          Lakehouse/Landing/Files/Parcel.Events has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Parcel.EventStatusIsKnown</span>
<span class="terminal-status-green">          Lakehouse/Landing/Files/Parcel.Events has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Parcel.CurrentStatusMatches</span>
<span class="terminal-status-green">          Warehouse/Operations/Parcel.StatusEvent has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Parcel.StatusIsKnown</span>
<span class="terminal-status-green">          Warehouse/Operations/Parcel.StatusEvent has been loaded since this validation passed</span>

<span class="terminal-status-green">Build   Green</span>
  Installed estate consistent (30 objects)

Slowest loads
  Lakehouse/Landing/Tables/Parcel.Event          11.9s
  Lakehouse/Landing/Tables/Parcel.CurrentStatus  7.2s
  Warehouse/Operations/Parcel.StatusEvent        5.2s
  Warehouse/Operations/Parcel.LiveStatus         3.2s
  Lakehouse/Landing/Files/Parcel.StatusFiles     3.0s

Largest changes
  Warehouse/Operations/Parcel.LakehouseCurrentStatus  read 2  +2 ~0 -0 !0
</code></pre>
</figure>
<!-- /cli-capture -->

Load and Build are Green. Tests are Amber even though their previous runs succeeded: the source data was loaded after those runs. [Run the installed validations](../operate/index.md#3-run-installed-validations) before treating those results as current. Health exits non-zero while it reports these findings; that is not a failed Load.

In Operations’s SQL query editor:

```sql
SELECT [Parcel ID], [Status], [Depot]
FROM Parcel.LakehouseCurrentStatus
ORDER BY [Parcel ID];
```

You should see `P-1001` (`In transit`, `Central`) and `P-1002` (`Delivered`, `South`). `Parcel.CurrentStatus` continues reading Operations' `StatusEvent` Table while `Parcel.LakehouseCurrentStatus` reads Landing's data.

The source identity in `shortcuts.yml` stays the same even when [workspace mappings](../environments/index.md) point to different physical items.

## Ordering stays within selected items { #order-selected-work-not-every-related-item }

Python imports and supported Warehouse SQL references supply dependencies automatically. An explicit `Dependencies` field overrides inference (including `Dependencies: []`), and Spark SQL Tables and Views always require `Dependencies` explicitly. Items can read from each other — [data cycles](../across-catalogues.md#cycles) are ordered deterministically during Load, while physical Build actions must remain acyclic.

When you run an item-wide Load across both `Landing` and `Operations`, Weaver loads producers before consumers and automatically waits for OneLake publication and SQL endpoint readiness between engines. The Shortcut View has no Load step of its own, while its consuming `LakehouseCurrentStatus` Table does.

Dependencies never pull in items you did not select: Build rebuilds affected descendants only inside selected items, and Load runs only within selected items. Plain `--name` Load runs just the matching objects, in dependency order and with the readiness waits their reads need; see [Run part of an estate](../selective-runs/index.md) for adding producers or consumers with `--ancestors` and `--descendants`.

A physical Shortcut or a direct reference to an external table points to data Weaver does not manage, so it has no managed producer to build or order. See [Shortcuts and existing data](../../lakehouse/shortcuts.md) and [Dependencies](dependencies.md).

## Extend the same coordination to a model

A semantic model's `Weaver.Source` annotation connects a model table to a managed Lakehouse or Warehouse source so estate Load refreshes the model after its upstream data loads and Health flags when the model falls behind. Linked Reports deploy after their model and have no Load or Test step of their own.

Run `weaver initialise --semantic-model Parcel --example Parcel` in this project folder. Because Landing and Operations already exist, Initialise generates the inline `Parcel` model and Report plus `ParcelLakehouse` and `ParcelWarehouse`, which read their `CurrentStatus` objects. Build data items first, then build the models (using an existing SQL connection in Fabric); see [Connect a managed Fabric source](../../semantic-models/managed-sources.md).

Next, see [Workspace and environment mappings](../environments/index.md) to deploy the same project to development and production, [How Weaver works](../../getting-started/how-weaver-works/index.md) for the full lifecycle, or [Design principles](../../getting-started/how-weaver-works/design-principles.md).
