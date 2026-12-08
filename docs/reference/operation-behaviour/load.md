# Load behaviour

Load executes installed Table/Folder work and semantic-model refresh. Catalogue-backed runs use installed definitions; source edits have no effect until Build. Without a catalogue, explicit semantic models refresh using configured targets or their own names and record no Weaver state. Reports have no Load.

## Selection

Logical items may be positional or use the repeatable legacy `--item` option. Naming none selects every item recorded in catalogue installations; an explicitly named uninstalled item is an error. See [Shared selection and identity](shared-selection-and-identity.md) for item and installed-object forms.

Within that item boundary, Load has three selection modes:

- **Item-wide:** with no `--name` or `--stale`, select every installed loadable owned by the items.
- **Stale:** `--stale` selects loadables whose Load assessment is not Green. It uses the same current-state, age and managed-ancestor rules as Health. `--as-of` is a zoned ISO-8601 cutoff, defaults to 24 hours before the run started and is valid only with `--stale`. An empty stale selection succeeds.
- **Named:** repeatable `--name` is a case-insensitive whole-name regular expression, not a glob or substring. Every pattern must match; when nothing matches and more than ten installed objects exist, the error lists the closest names and the total count rather than printing every name. Matches are deduplicated. Use `Parcel[.]Events` for a literal dot. Lakehouse names can require `Tables/` or `Files/` to disambiguate, or full identities such as `Lakehouse/Landing/Tables/Parcel.Events`. Without expansion only the matches run. They run in dependency order: a match waits for any other match it reads, directly or through objects that do not run, with the endpoint refresh or OneLake publication that read needs. No unmatched load is added.
- **Expanded:** `--ancestors` and/or `--descendants` recursively expand original selected loadables separately within requested installed items. Their union runs in dependency order with required endpoint/publication barriers. Use named selection to choose a narrow seed; newly added descendants do not seed a second ancestor closure. For RawEvents → Events → Daily → Summary with Depot → Daily, both flags from Events select RawEvents/Events/Daily/Summary, not Depot. An omitted prerequisite is not automatically refreshed.

`--name` may be combined with `--stale`; freshness filtering and requested expansion follow the installed selection rules. `--reload` and `--stale` are mutually exclusive. Catalogue-free refresh rejects names, stale, reload and both expansion flags; name explicit models or use PowerBI/project selectors with `--source` for project context.

## Planning and ordering

Every catalogue-backed selection uses the installed dependency graph. Selected upstream work precedes selected downstream work, but dependencies never add an unselected item. Stale and named planning may cross an omitted loadable, View, Shortcut or unrequested item to preserve an ordering relationship between selected nodes without executing the omitted node.

Where an installed cross-engine path requires it, planning inserts SQL-endpoint refresh or OneLake-publication readiness barriers between selected work, including between named matches whose path crosses one.

An unresolved installed dependency, ambiguous physical address, unknown name or unsupported reload selection is rejected during planning. `--reload` accepts Tables only; selecting a Folder rejects the whole request before execution, including in a dry run.

A dependency cycle is not rejected. Load places the members of each cycle in a fixed order, by target kind, target name and logical identity, and breaks cyclic ordering constraints for execution. Each selected member runs once per invocation, without convergence iteration; dependencies closing a cycle can read earlier-run results. The report carries an info message with code `dag_cycle` naming the members. Health does not compare load times between members of a cycle.

## Dry run

`--dry-run` reads catalogue state, builds the selected graph and resolves each selected primitive and target. It does not dispatch authored work, refresh an endpoint, wait for publication, open a run record, write Log, LoadStatus or LoadStatistic, reset a bookmark, or change a target.

Dry-run nodes are `validated`, `invalid` or `blocked`. The report is `succeeded` only when the plan validates; an empty stale plan also succeeds. Otherwise it is `invalid`. A reload dry run validates the Table-only restriction without resetting or emptying anything.

The text output uses the [shared dry-run frame](../cli.md#dry-runs). Each item is listed as `Logical → physical`, with its Tables and Folders under **Load** and semantic models under **Refresh**, where Power BI reloads the model's data. Each object names the loads it waits for. Here two `--name` patterns select three Tables in one Warehouse, and `Exercise.WithinGroupReader` waits for `Exercise.WithinGroup`:

<!-- cli-capture: {"id": "202-load-named-dry-run", "title": "Load dry run · two names, in dependency order"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load dry run · two names, in dependency order">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load (dry run)

  Read catalogue                                                           3.1s
Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                          0.0s
  Execute                                                                  0.1s
<span class="terminal-status-green">✓ Load (dry run)                                                           3.1s</span>

Load plan (dry run) — Workspace Parcel Development

Warehouse/Operations → Operations
  Load
    3 tables
      Exercise.DuplicateKey
      Exercise.WithinGroup
      Exercise.WithinGroupReader (after Exercise.WithinGroup)

Totals
  Load      3

175 objects left out (not selected).

Run weaver load without --dry-run to apply this plan.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

Endpoint refreshes and OneLake publications are not listed as work; a note names each wait, such as `Warehouse/Operations waits for the SQL endpoint of Landing to refresh.` `--stale` counts what it leaves out as up to date; `--name`, `--ancestors` and `--descendants` count what they leave out as not selected.

With `--reload`, each selected Table is listed once, under **Drop, data lost**, as emptied and reloaded from the start, with the loads it waits for. A warning says that its rows and load progress are lost.

`--json` returns the full report.

## Execution

Load schedules ready nodes under installed dependency ordering and resource limits; independent nodes may run concurrently. Longest-downstream-chain priority does not promise optimal duration-aware scheduling. `--concurrency N` / Python `concurrency=N` adds a total scheduled-node cap across the call, not per item, alongside configured limits. Table and Folder code applies its installed contract; a Load run does not reparse the source project.

Static means load once for the installed generation. An ordinary run that reaches an already-loaded static object records a static skip and does not call its authored source or advance its bookmark. An established static object is Green regardless of age and is therefore excluded by `--stale`. Reload resets the generation state first, so a selected static Table runs again.

## Track changes

On a keyed Table declared `Track changes: true`, Load keeps rows it replaces or removes as **ended rows** instead of overwriting or deleting them in place:

- **Current rows** carry the live delete datetime sentinel; **ended rows** carry the load's UTC instant in `Row delete datetime` (Warehouse) or `row_delete_datetime` (Lakehouse).
- Change detection, delete claims, unique-key checks and stability counts run against current rows only.
- At the load's single instant, a changed key ends its current row and inserts a new current row carrying the original insert datetime; a removed key ends its current row; a returning key inserts a fresh row with the load's instant.
- The write commits atomically (one Delta `MERGE` on a Lakehouse, one transaction on a Warehouse), so a refused or failed load leaves the Table unchanged and an unchanged load writes nothing. Statistics count keys inserted, updated and removed.
- Ended rows are transient: `--reload` and rebuilds drop them along with the rest of the Table. Readers see every row unless they filter to current rows (such as `Table.dataframe(is_current=True)` in Python).

## Key and clustering reconciliation

Build creates a Table with its declared primary key and `Cluster by` columns and publishes them to `_.KeyDictionary`. After that, each Load reconciles the physical Table against `_.KeyDictionary` before writing:

- **Warehouse:** every generated load procedure calls `_.[Reconcile keys]` first (reading `_.KeyDictionary` through the item's `_.KeyDictionary` view). If the primary key constraint differs, it is dropped and recreated in one transaction. If `Cluster by` differs, one transaction copies the Table into the new clustering, swaps names, drops the old Table and restores the primary key while keeping all columns, identity values and dependent views. A primary-key repair failure raises error `51040` before the load writes; a clustering repair failure changes nothing and the load continues. A Table with `Has load procedure: false` can be reconciled manually with `exec [_].[Reconcile keys] @object_name = 'Schema.Object'`.
- **Lakehouse:** `Table` compares `_.KeyDictionary`'s `Cluster by` row with `DESCRIBE DETAIL` and alters and optimises the Table once when they differ (a full `OPTIMIZE` when already clustered). A Lakehouse primary key is not a physical constraint.

An object with no `Primary key` or `Cluster by` row in `_.KeyDictionary` is left unchanged in that respect (removing the `Cluster by` header leaves existing clustering alone; an empty `Cluster by:` removes it). Any repair made or clustering repair error is reported on `LoadResult` (`repaired`, `repair_error`) and in the run report.

## Rejects and thresholds

A fault is anything that keeps a load from publishing everything it staged: an error, a stability breach, or rejected rows or files. Each Table's and Folder's declared thresholds decide whether that one object publishes. Its [fault tolerance](#fault-tolerance) decides what its failure does to the rest of the run.

Rows that violate the installed key or null rules, and staged files that violate the Folder's `File key`, are rejects. The load keeps them with their reasons in the sibling `<Object>_Reject`, whatever happens to the load, until the next Build reconciles it away with the load's staging. Then:

- without `--fault-tolerant`, any reject refuses the load before it modifies its target, and the node fails, with a message such as `1 of 101 rows were rejected; without fault tolerance any reject refuses the load, so the target was not modified`;
- with `--fault-tolerant`, the load refuses when rejected ÷ staged × 100 is over the object's `Reject percentage threshold` (default `5`; staged rows for a Table, staged files for a Folder). A refused load writes nothing and the node fails, with a message such as `20 of 220 rows were rejected, 9.1%, over the 5% reject threshold; the target was not modified`;
- otherwise the accepted rows or files are published and the node is `succeeded_with_rejects`.

The reject threshold applies to every load however small; `Stability row threshold` does not gate it and nothing waives it. `0` refuses any reject and `100` never refuses for rejects. To publish a load it refuses, fix the source or change the declared threshold and rebuild.

A declared delete/update stability-threshold breach also never modifies the target. Fault tolerance changes whether that refusal is raised or returned, not whether the change is applied. An incremental merge that would violate an existing unique key is fatal regardless of fault tolerance and does not modify the target.

`--ignore-stability-threshold` / Python `ignore_stability_threshold=True` waives declared delete/update thresholds for this invocation only. Use it only when the large change is intended. It does not waive the reject threshold or null/unique-key checks, and does not change fault tolerance, selection, declarations or bookmarks. Without that override the refusal above applies.

### Upgrading to 0.12

Weaver 0.12 adds columns to `_.TableDictionary` and `_.FolderDictionary`, adds `Cluster by` to `_.KeyDictionary`, and updates Warehouse load procedures. On the first Build with 0.12, Weaver reshapes existing Build-written dictionary tables in place while keeping every installation's rows, upgrades 0.11 Python document signatures in place, and reinstalls every generated Warehouse load procedure plus `_.Load`, `_.Test`, `_.[Reconcile keys]` and the `_.KeyDictionary` view. No existing Table is rebuilt for the upgrade. Once load procedures redeploy and Fabric Environments are republished, a fault-tolerant load that rejects more than 5% of what it staged refuses instead of publishing the rest; declare a higher `Reject percentage threshold` on any Table or Folder that should keep publishing at that rate. A Warehouse refusal whose message contains `%` is now raised with that message, not as an empty syntax error.

## Reload

`--reload` reconstructs each selected Table from zero. Immediately before a reached Table executes, Weaver writes and flushes pending Load state and the initial bookmark boundary, empties the target, then calls the installed load against that reset state.

Reload itself adds no descendants; an explicit ancestor/descendant expansion can enlarge the final destructive selection. A node never reached retains its previous target, bookmark and status. A failed reached reload is not rolled back: its target may be empty or partially reconstructed, its bookmark remains at the initial boundary and its current state records the failure. A later ordinary load starts from that reset boundary; rerun with `--reload` when full reconstruction is still required.

## Fault tolerance

`--fault-tolerant` / Python `fault_tolerant=True` decides how much of the run may continue after a failure, and each Table's or Folder's `Fault tolerance` decides what its own failure does. A failure is a failed load (an error, or a refusal at any threshold) or a node that could not be resolved.

| Run | `Fault tolerance` of the failed load | Effect on the rest of the run |
| --- | --- | --- |
| Not fault tolerant | Anything | `stop` |
| Fault tolerant | Not declared, or `continue` | `continue` |
| Fault tolerant | `block` | `block` |
| Fault tolerant | `stop` | `stop` |

- **`continue`:** the load's readers run on what it last published. The run report adds a `load_ancestor_unestablished` warning naming each reader that ran on a failed load's last state, directly or through another load that did.
- **`block`:** everything beneath the failure is pruned, transitively and through endpoint refreshes and OneLake publications. Independent branches run. A pruned node is reported `pruned`, with a `dependency_pruned` warning naming the failed node that caused it, such as `Not run, and nothing recorded: Lakehouse/Landing/Tables/Exercise.Reading failed`.
- **`stop`:** nothing new starts anywhere. Work already running finishes and settles; work not started is reported `pending`, or `pruned` when it reads the failed load directly.

The run can make a declaration stricter, never looser: without `--fault-tolerant` every failure stops the run, and any reject refuses its load. Undeclared objects take the run's choice, so a project that declares nothing schedules as before.

A failed endpoint refresh or OneLake publication wait, or a node that could not be resolved, prunes its readers whatever their producers declare: they would read data that is not there. An endpoint refresh or publication shared by several loads runs past a failed or pruned load, and each reader behind it is judged by the loads it reads, so one `block` failure does not prune an unrelated reader of a shared refresh.

Fault tolerance does not turn a failed node or run into success. Tests and Assumptions are never pruned: [`weaver test`](test.md) checks the data as its loads last published it.

## Outcomes

Executed nodes use `succeeded`, `succeeded_with_rejects`, `failed`, `pruned`, `skipped` and `pending`:

- `pruned` means a failure upstream kept the node out of the run, and nothing was recorded for it;
- `pending` means a stopped run did not start otherwise-ready work; and
- `skipped` records policy or host behaviour such as a static skip.

When a run without `--fault-tolerant` fails, Weaver records the run and then raises `LoadError` carrying the complete report.

The execution report is `succeeded`, `succeeded_with_rejects`, `partially_succeeded` or `failed`. A pruned node counts as not completed. An empty execution succeeds. The CLI exits `0` only for the two successful statuses; failed, partial and invalid dry-run reports exit `1`. Its summary counts pruned nodes as `pruned beneath a failure`. Pre-plan catalogue, selection or capability errors have no run report. For an intolerant execution failure, the CLI renders the carried partial report before the error.

## Persistent state and partial effects

In catalogue mode every node in an executed plan, including barriers and pending nodes, receives one append-only Log row. A pruned node receives none, and its LoadStatus keeps its last real outcome; Health reads the pruned chain from ancestry. Each other logical loadable receives current LoadStatus; executed primitives also write LoadStatistic. Required catalogue writes are flushed before a completed report is returned or an intolerant failure is raised. A catalogue write failure is an operation failure.

A bookmark advances only when executed work establishes a clean successful boundary. Rejecting, failed, pruned, pending and static-skip outcomes do not advance it. Dry runs write no state.

Load has no operation-wide transaction or rollback. Earlier successful nodes, tolerated valid rows/files, failure evidence and partial target changes remain when later work fails. Rerunning selects from the installed graph and current state again; `--stale` is the state-based catch-up mode.

## Host qualification

Warehouse loads execute over TDS. Lakehouse Spark SQL uses Spark. Python-authored Lakehouse loads executed from a desktop require a configured Fabric Environment in which Weaver can be imported; execution inside an existing Fabric session uses that session. Capability, authentication and transport failures are operation or node failures according to whether a report has been opened.

## Several catalogues

Repeating `--catalogue` (Python `catalogue=[...]`) with more than one value makes one run over the catalogues' joined graph. Catalogue forms, the working workspace, labels and the join are as for [Health](health.md#several-catalogues).

**Selection.** Positional items take the forms Health's `--item` accepts: `Kind/Name` for the working workspace's catalogue, `Workspace/Kind/Name` for another's, a bare `Workspace` for every item of its catalogue, and `Workspace/Warehouse/Catalogue/Kind/Name` where one workspace holds two catalogues given. `PowerBI` and `PowerBI/<project>` select the working workspace's project models. A named item its catalogue does not install is a command error. A catalogue with no named item runs nothing.

With no items, the run covers the working workspace's configured catalogue if it is given, otherwise the one catalogue given in the working workspace. Several catalogues there, none configured, or none in the working workspace, is a command error.

`--name`, `--ancestors`, `--descendants`, `--reload`, `--fault-tolerant`, `--concurrency` and `--dry-run` apply to the joined graph as to one catalogue. Items bound what runs; ordering passes through unrequested items, so two selected objects keep their order through a View or Shortcut another catalogue owns. `--stale` assesses each requested object with ancestry through every catalogue given.

**Reading.** Each catalogue is read once before planning. A catalogue that cannot be read refuses the run before any work; there is no run report.

**Barriers.** A physical Shortcut onto another catalogue's Warehouse Table adds that Table's OneLake publication before the reader's SQL endpoint refresh. When the run does not load that Table, the publication waits for the commits of the Table's last successful load, read from its catalogue; with no such load that wrote rows, it does not wait. A requested Lakehouse read through its SQL endpoint is refreshed before its readers even when nothing that fills it runs. A failed refresh or publication prunes its readers, including with `--fault-tolerant`.

**Execution and records.** Each node runs in its catalogue's workspace with the working workspace's Environment, and is recorded in its own catalogue. Every record in the run carries one workflow ID. Warehouse lanes are per workspace and Warehouse; `--concurrency` caps the whole invocation. A run with Spark work is sent to Fabric once, to the workspace of the first catalogue, in the order given, with a requested Lakehouse. Each report node carries its catalogue's label as `catalogue`, and the report lists `catalogues` in the order given.

Loading another team's objects writes to its catalogue and runs in its workspace; see [Permissions](../permissions.md).

See [`weaver load`](../cli/load.md), [Health](health.md), [Catalogue schema](../catalogue-schema.md), and [Shared selection and identity](shared-selection-and-identity.md).
