# Reading the catalogue

When a load fails, the catalogue tells you what was installed, what ran and which work needs attention. Weaver keeps those records in a Fabric Warehouse, under the `_` schema. You choose that Warehouse in workspace configuration.

Project source, workspace configuration and catalogue state answer different questions:

- project source declares what should exist;
- workspace configuration says where Build should install logical items;
- the catalogue records what Build installed and what Load and Test did afterwards.

Catalogue-mode Load, Test and Health use recorded state. Standalone Power BI deployment or refresh and source or file-mode validation can run without a catalogue; they return reports rather than persisted Weaver status and history. An edited source validation can therefore be tested without first installing it.

## How to read the `_` schema

Catalogue rows use logical item identity so state remains attached to project concepts even when physical target names differ. `_.Installation` connects each logical item to its physical target.

The tables answer four groups of questions:

1. What did Build install and declare?
2. What is the current operational state?
3. What happened in earlier operations?
4. Which installed objects still borrow data from another estate?

The tour groups installed source and Power BI records by the question they answer. See [Catalogue schema reference](catalogue-schema.md) for exact columns, keys, types and stored values.

## Installed and declaration state

Build reconciles these tables for the logical items it installs.

| Table | What it tells you | Inspect it when |
| --- | --- | --- |
| `_.Installation` | Which physical Fabric target holds each logical item and which item declaration is installed there. | You need to connect logical catalogue rows to a physical target. |
| `_.Registry` | Which objects Build certified as installed, their physical kind and their role in the estate. | You need to separate Weaver-installed objects from unrelated objects or see whether source differs from the installed generation. |
| `_.SchemaDictionary` | Which schemas the installed declarations use and how those schemas are described. | You need installed schema-level documentation. |
| `_.TableDictionary` | The installed declarations for Tables and Views, including their descriptive, key and load metadata. | You need to understand what an installed Table or View is meant to represent or how it loads. |
| `_.FolderDictionary` | The installed declarations for managed Folders and the file scope each declaration owns. | You need to understand a Folder's purpose or managed file boundary. |
| `_.ColumnDictionary` | Authored column descriptions and Weaver-managed surrogate columns. It is not a physical column inventory. | You need installed column documentation or need to identify a managed identity column. |
| `_.KeyDictionary` | Declared primary and unique keys, and each Table's `Cluster by` columns. | You need to understand how rows are identified and how a Table is clustered. |
| `_.ForeignKeyDictionary` | Declared relationships between column sets, including cross-item relationships. | You need to trace relationship metadata; the rows do not imply database constraints. |
| `_.TestDictionary` | Which Tests and Assumptions Build installed and the descriptive metadata for each. | You need to inventory validations or distinguish their kinds. |
| `_.Dependency` | Authored dependency references and the logical objects to which Weaver resolved them. | You need to explain Build impact or Load and Test ordering. |
| `_.Shortcut` | Installed logical and physical Shortcut declarations and their targets. | You need to trace how an item presents data owned elsewhere. |
| `_.SemanticModel` | Registered deployed models, descriptions and signatures. | You need the recorded model definition. |
| `_.SemanticModelTable` | Model tables and their recorded managed-source modes and access. | You need table-level source lineage. |
| `_.SemanticModelColumn` | Recorded model columns, including engine-inferred calculated columns. | You need native column metadata. |
| `_.SemanticModelMeasure` | Native measure expressions and formatting. | You need the recorded measure definition. |
| `_.SemanticModelRelationship` | Native relationship endpoints and behaviour. | You need the recorded relationship metadata. |
| `_.SemanticModelTest` | DAX validation queries and their supported Expected-source metadata. | You need installed semantic validation work. |
| `_.LineageNode` / `_.LineageEdge` | Build's per-item projection of the installed dependency graph, keyed so reports can draw lineage without resolving references. | You need lineage for a report or dashboard. |

Models and Reports also have Installation and Registry rows when a catalogue is used. Linked Reports carry their model dependency; a Report has no data refresh or Test step of its own. Source edges describe resolved managed and registered lineage, not every unmanaged external connection.

`_.Registry` records which objects are certified as installed; a physical object can exist in Fabric without being registered here. Interpret a Registry row together with its `_.Installation` binding.

## Current operational state

These tables answer what is true for an object as it is installed now. Rebuilding that object resets or replaces the applicable current state.

| Table | What it tells you | Inspect it when |
| --- | --- | --- |
| `_.Bookmark` | The incremental read boundary established by a loadable object's latest clean Load. | You need to understand where the next incremental read begins or whether a clean Load has completed. |
| `_.LoadStatus` | The current Load or refresh outcome for recorded data subjects, including registered models. | You need the Load state used by Health. |
| `_.TestStatus` | The current outcome and finding count for each installed Test and Assumption. | You need the validation state used by Health. |

A rebuilt loadable object or validation starts with fresh current state. These tables record the current result rather than full run history.

## Operational history

History remains after an object is rebuilt.

| Table | What it tells you | Inspect it when |
| --- | --- | --- |
| `_.Log` | A history of settled Weaver work, correlated by workflow. | You need to reconstruct a run or investigate a failed or blocked unit of work. |
| `_.LoadStatistic` | The row counts and timing recorded for each Load. | You need to understand what a Load moved or compare activity across runs. |

`_.LoadStatus` gives the current outcome. `_.LoadStatistic` gives the activity for a particular Load. A load pruned beneath a failure records nothing: its current status stays its last real outcome, with no new Log row or load statistic.

## Mirrored and borrowed state

Mirror establishes a development catalogue from another installed estate. Selected data can remain borrowed while changed objects are built locally.

| Table | What it tells you | Inspect it when |
| --- | --- | --- |
| `_.Mirror` | Which installed objects still borrow data, where that data comes from and what presents it at the development target. | You need to distinguish borrowed objects from locally materialised objects or trace borrowed data to its source. |

`_.Mirror` is created when borrowed state is first recorded, so an estate that has never borrowed data may not contain it. A development catalogue can describe a mixed estate: a Registry object with a corresponding live Mirror row is borrowed; an installed object without one is local. Building a changed borrowed object locally marks its Mirror row deleted after the installation succeeds; the row stays as the record of the catalogue mirrored.

Current Load state for borrowed data remains with the source estate; work performed locally is recorded in the development catalogue. [Borrowed and local data](../estate/mirror/borrowed-and-local-data.md) explains the user model.

## Inspecting the catalogue { #inspect-the-catalogue-change-it-through-weaver }

Query the `_` schema to inspect an estate, and avoid editing catalogue rows by hand. Use Build, Load, Test, Mirror, Wipe and Unbind for state changes; manual writes can leave recorded state out of step with the installed objects and bindings it describes.

Use Health and command reports for normal operation, and read-only catalogue queries when you need more detail. Exact publication rules and schema definitions are in [Catalogue schema reference](catalogue-schema.md).
