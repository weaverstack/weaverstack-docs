# How Weaver works

A Weaver project holds the definitions for a Fabric estate: Lakehouses, Warehouses, semantic models and Reports. Workspace configuration maps their logical names to physical items, and the catalogue records what is installed and what has run. Four operations connect those three things.

```text
project source
    ↓ Build
installed definitions and work
    ↓ Load
data + current load state
    ↓ Test
current validation state
    ↓ Health
estate assessment
```

Keeping these four steps separate makes it clear what you are changing at any point. Editing a file changes your project; Build installs that definition into Fabric; Load runs the installed work to refresh data; Test checks the resulting data. Each step reads the state the previous one recorded in the catalogue instead of re-reading whatever happens to be in your working directory.

## The project holds the source

Python and SQL define data work under `Lakehouse/` and `Warehouse/`. Native model and Report definitions live under `PowerBI/`. Models use standard TMDL, with optional overlays and Weaver annotations for refinements and modelling rules. Tests and Assumptions sit alongside the items they check.

Your project files use logical names rather than development or production item names. Workspace configuration maps those logical names to physical Fabric items, so the same source works in every environment.

[Projects and estates](../../estate/projects-and-estates.md) describes how a project is laid out. [Logical and physical items](../../estate/environments/logical-and-physical-items.md) covers how items bind to Fabric. [Weaver documents](../../reference/weaver-documents/overview.md) documents what each file declares.

## Build installs definitions

Build reads your Weaver documents and workspace configuration, works out what needs to change in the target Fabric items, applies those changes, and records the new installed generation in the catalogue. It also deploys native semantic models and their linked Reports. Build does not run data loads or refresh models.

Each kind of document installs something different:

- Tables and Folders install stored targets and load routines.
- Views install query-defined relations directly.
- Tests and Assumptions install validations for later Test runs.
- Shortcuts install connections to existing data.
- Warehouse programmables and schema metadata install definitions with no Load step.

Editing a document only changes your local project files; the change takes effect in Fabric once Build installs it.

Build Lakehouse and Warehouse work first, then build semantic models and Reports in a second call against the same project so the model build can read the metadata the first build installed. A workflow can run both in sequence.

## Load runs installed work

Load reads the installed items and bindings from the catalogue. It runs Table and Folder loads and refreshes registered semantic models in dependency order. Without an item selector it runs the whole installed estate, loading selected sources before the consumers and model refreshes that depend on them.

Because Load runs what is installed in the catalogue, an unbuilt edit on disk does not affect Load until the next successful Build.

Each consumer keeps its own bookmark of what it has processed, so a failure in one branch does not wipe out progress in independent branches that finished. Views, Tests, Assumptions, Shortcuts, Warehouse programmables and schema metadata have no Load step of their own, though other loads can read from them. Reports have no Load or Test step either; they read from their semantic model.

[Dependencies](../../estate/connected-items/dependencies.md) explains the dependency graph, Incremental load via bookmarks in [Lakehouse](../../lakehouse/incremental.md) and [Warehouse](../../warehouse/incremental.md) shows bookmarks in practice, [Incremental loading](../../reference/incremental-loading.md) specifies the contract, and [Fault tolerance](../../estate/recovery/fault-tolerance.md) explains what happens when a node fails.

## Test checks the data

Test reads the catalogue and runs the installed validations in its selection. A Test compares expected and actual rows; an Assumption returns rows that break a rule and passes when it returns none. Both work in SQL or Python against Lakehouse and Warehouse data, and in DAX against a semantic model (including comparing a DAX result against an independent SQL query over its managed source).

Each validation records its current outcome and history in the catalogue. With a catalogue configured, an edited validation takes effect once Build installs it. In file mode (selected with `--file`, or when running without a catalogue), Test reads validation files directly from disk and records nothing. `--source` chooses the project folder; it does not switch to file mode when a catalogue is configured.

[Testing Warehouse data](../../warehouse/tests.md) and [Testing Lakehouse data](../../lakehouse/tests.md) walk through validations for each item.

## Health reads the whole estate

Health pulls Build, Load and Test state into one report, graded Green, Amber or Red. Without an item selector it covers the whole managed estate, including registered model refreshes and their DAX validations. It reads recorded catalogue state and, by default, checks the physical inventory of the selected targets without running any load or validation code or changing what is installed.

Looking at the estate as a whole catches staleness that isolated runs miss: if a source loads after a downstream Table or model last ran, Health flags the downstream work as behind even though its own last run succeeded.

[State and Health](../../estate/catalogue-and-health/state-and-health.md) explains how each grade is assigned.

## Selection and scope { #each-operation-draws-its-own-boundary }

Build selects items from your project and resolves their configured physical targets. Load and Test select from what is installed in the catalogue and follow the bindings Build recorded. Catalogue-free operations, such as standalone Power BI deployment and file-mode validation, read configuration and source files directly. Dependencies can bring in related work inside a selected item and set its order, but they do not pull unselected items into the run.

[Operation behaviour](../../reference/operation-behaviour/index.md) documents the exact selection, ordering, state changes and failure rules for each operation. [Sessions and execution contexts](../../estate/automation-and-deployment/sessions-and-hosts.md) covers running several operations together through a Session or workflow.

## Develop against existing data

Mirror lets you borrow unchanged data through Warehouse Views and OneLake Shortcuts while Build makes local only the objects you change and the objects that read them, keeping the same logical names and commands. [Borrowed and local data](../../estate/mirror/borrowed-and-local-data.md) explains how that works, and [The development cycle](../../estate/development-cycle.md) walks through day-to-day changes.

[Design principles](design-principles.md) explains the thinking behind these choices.
