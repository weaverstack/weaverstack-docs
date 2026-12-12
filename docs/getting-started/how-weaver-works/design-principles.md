# Design principles

Weaver separates what a project declares, what Build installs, and what Load, Test and Health do with it. Those choices shape how projects behave once they span several Fabric engines, environments and partial failures. [How Weaver works](index.md) walks through the operations themselves; this page explains why they are designed that way.

## Natural authoring

SQL and Python stay readable as SQL and Python. In a Weaver document, the SQL body is ordinary T-SQL or Spark SQL with its metadata in a comment block that the SQL engine accepts as-is, and Python stays a normal module with classes and imports.

Weaver asks for the small amount of metadata the lifecycle needs — a logical identity such as `Parcel.Event`, the owning item, and any keys or schema details — without inventing a templating layer or making you repeat dependencies that are already visible in code.

In practice:

- Python imports and supported T-SQL references supply dependencies automatically.
- Spark SQL Tables and Views require an explicit `Dependencies` field (including `Dependencies: []` when there are none).
- An explicit `Dependencies` field overrides inference rather than adding to it.
- `Lineage`, foreign keys and other descriptive metadata document the estate without creating execution dependencies.
- Physical workspace, Lakehouse and Warehouse names live in workspace configuration rather than in SQL or Python source.

See [Weaver documents](../../reference/weaver-documents/overview.md), [Dependencies](../../estate/connected-items/dependencies.md) and [Common metadata](../../reference/weaver-documents/common-metadata.md) for the full authoring rules.

## Declaration and execution are separate

Build interprets project files, resolves physical targets and installs definitions and load code into Fabric. Load and Test then run against that installed generation in the catalogue rather than re-reading whatever happens to be on disk. Editing a source file changes your project; Fabric changes once Build installs it.

Separating installation from execution is what makes frozen Build bundles, repeatable runs and inspecting what is currently deployed possible. It also keeps Build failures, Load failures and validation failures distinct, each with its own recorded state. [How Weaver works](index.md) describes the lifecycle, and [operation behaviour](../../reference/operation-behaviour/index.md) documents each operation in detail.

## Reconcile change rather than recreate the estate

Instead of rebuilding everything on every change, Build compares your declarations, catalogue records and physical Fabric inventory. Signatures pick out changed definitions, managed dependencies identify affected downstream objects inside the selected items, and unchanged objects stay in place. Load uses bookmarks and current health to run only outstanding data work.

Development works the same way. Rather than copying and reloading all of production data on every branch, Mirror forks the installed catalogue and exposes unchanged source data through OneLake shortcuts and Warehouse views. Objects you change, and the objects that read them, become local when Build installs them; everything else stays borrowed.

Each command still has explicit reset behaviour where needed: `Incremental` has specific meanings for Tables and Folders, rebuilding a Table or Folder resets its current Load state and bookmark, `--reload` reconstructs selected Tables, and re-mirroring resets the destination boundary to a fresh source baseline.

See [incremental Build selection](../../estate/selective-runs/build-selection.md), [Incremental loading](../../reference/incremental-loading.md) and [Mirror and materialisation strategies](../../estate/mirror/strategies.md) for the details.

## Fabric-native by construction

Build installs executable work into Fabric itself: Warehouse tables, views and procedures, Lakehouse runtime modules, and generated Spark runtime code. Load and Test run that installed work against the catalogue and physical items. Whether you trigger a run from a desktop CLI or from Python inside a Fabric notebook, the installed code and its state live in Fabric rather than in an external service that has to stay running.

Because project definitions and operational state live in Fabric, the same project can be built and operated from either a desktop or a notebook. The exact invocation still depends on the host, and some interactive CLI commands have no direct notebook equivalent.

See [Portable execution between desktop and Fabric](../../estate/automation-and-deployment/portable-execution.md) and [Sessions and execution contexts](../../estate/automation-and-deployment/sessions-and-hosts.md).

## Operational state is data

Run logs alone make it hard to tell which version of a table is installed, where an incremental load should resume, whether a validation is stale, or which objects are still mirrored from another estate. Weaver stores those facts in SQL tables in the catalogue alongside run history and row counts. Workflow IDs tie related runs together, and Health combines installed state, run results and physical inventory into a single view.

The catalogue keeps installed definitions, current status, run history and mirrored objects in separate tables, and managed row-audit timestamps track when rows were inserted, updated or deleted.

That state remains queryable after every run, including partial or failed runs. See [Reading the catalogue](../../reference/catalogue-tour.md), [State and Health](../../estate/catalogue-and-health/state-and-health.md), [Row auditing and operational history](../../estate/catalogue-and-health/row-auditing.md) and the [catalogue schema reference](../../reference/catalogue-schema.md).

## Failure is local

> **A large estate is not one atomic transaction. Fail the affected work, keep what depends on it from building on it, and preserve what completed.**

Failure policy is operation-specific. A fault-tolerant Load can continue independent selected work after one node fails, and each Table or Folder can declare `Fault tolerance` to choose whether a failure lets readers run on its last published state, leaves them out of the run, or stops the run. Health shows what a failure left behind it. Test records each validation outcome. Build stops later installation barriers when their prerequisites fail. Completed work and its evidence remain visible rather than being hidden behind an operation-wide success flag or an imaginary rollback.

Build, Load, Test and Workflow have no operation-wide rollback. Recovery starts from the actual installed, data and catalogue state left behind; it is a new operation, not the continuation of a hidden transaction. [Fault tolerance](../../estate/recovery/fault-tolerance.md) explains the model, and [fault and outcome vocabulary](../../reference/operation-behaviour/fault-and-outcome-vocabulary.md) defines the exact outcomes and barriers.

## One project, many estates

Logical item and document names stay constant across environments while workspace configuration supplies the target workspace, catalogue and physical item names. Environment names stay out of SQL and Python source. Each catalogue records the generation and bindings installed in that workspace, and Load and Test follow those recorded bindings.

With Mirror, a development workspace can borrow data from another installed estate using the same logical names, materialising only the objects you modify. See [Logical and physical items](../../estate/environments/logical-and-physical-items.md), [Borrowed and local data](../../estate/mirror/borrowed-and-local-data.md), [The development cycle](../../estate/development-cycle.md) and [workspace configuration reference](../../reference/configuration-files/workspace-config.md).

## Principles of Data Engineering

Weaver implements the engineering practices documented in [Principles of Data Engineering](https://principlesofdataengineering.org/), an open companion book written from nearly a decade of running a large production data warehouse. The book covers the platform-independent reasoning behind change tracking, consumer bookmarks, load mechanics, dependency coupling and fault containment; this documentation covers how Weaver applies them in Microsoft Fabric.
