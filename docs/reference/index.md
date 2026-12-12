# Reference

Use Reference to look up current public interfaces, exact representations and operation behaviour. For a worked task, start with [Lakehouse](../lakehouse/index.md), [Warehouse](../warehouse/index.md), [Semantic models](../semantic-models/index.md), [Reports](../reports/index.md) or [Coordinate your estate](../estate/index.md).

## Find the definition for your item

| Item | Authored definitions and relevant interfaces |
| --- | --- |
| Lakehouse | [Python and Spark SQL Tables](weaver-documents/table.md), [Folders](weaver-documents/folder.md), [Shortcuts](weaver-documents/shortcut.md), [Python authoring](python/objects.md), [incremental loading](incremental-loading.md) and [runtime requirements](operation-behaviour/session-runtime.md#fabric-environment-qualification). |
| Warehouse | [T-SQL Tables](weaver-documents/table.md#t-sql), [Views](weaver-documents/view.md), [schema metadata](weaver-documents/schema-metadata.md), [programmables](weaver-documents/warehouse-programmable.md), [schemas, keys and managed columns](weaver-documents/schemas-keys-and-columns.md) and [incremental loading](incremental-loading.md). |
| Semantic models | [Native layout](power-bi/project-layout.md#model-discovery-and-identity), [TMDL merging](power-bi/tmdl.md), [annotations](power-bi/annotations.md), [extension API](python/semantic-models.md) and [DAX validations](power-bi/validations.md). |
| Reports | [Discovery and local model association](power-bi/project-layout.md#report-discovery-and-association), [deployment binding](power-bi/requirements-and-compatibility.md#report-binding) and [target mappings](configuration-files/workspace-config.md#targets). |

For Lakehouse and Warehouse validations, see [Test](weaver-documents/test.md), [Assumption](weaver-documents/assumption.md), [Python validation objects](python/validation.md) and [Test behaviour](operation-behaviour/test.md). Reports have no Load or Test step; refresh and validate their semantic model instead.

## Look up a shared operation

- [Selection and identity](operation-behaviour/shared-selection-and-identity.md) — item and document naming rules.
- [Load selection](operation-behaviour/load.md#selection) and [reload](operation-behaviour/load.md#reload) — `--name` regexes, `--ancestors`/`--descendants` and `--reload`.
- [Workspace execution settings](configuration-files/workspace-config.md#execution) — resource concurrency defaults, alongside `--concurrency` in [Build](cli/build.md), [Load](cli/load.md) and [Test](cli/test.md).
- [Build behaviour](operation-behaviour/build.md#inputs-and-selection) and [Model source mappings](power-bi/requirements-and-compatibility.md#source-mapping-and-connections) — source-item vs. model/Report builds and connection binding.
- [Health behaviour](operation-behaviour/health.md) and [Catalogue schema](catalogue-schema.md) — how state is assessed and stored.

## Complete reference areas

| Area | Use it to look up |
| --- | --- |
| [Permissions](permissions.md) | Workspace roles, tenant settings and Azure permissions each command needs. |
| [Using Weaver with AI agents](ai-agents.md) | Running Weaver from an agent, and the JSON each command writes with its exit codes. |
| [Weaver documents](weaver-documents/overview.md) | Authored locations, forms and metadata, including [schemas, keys and managed columns](weaver-documents/schemas-keys-and-columns.md). |
| [Semantic models and Reports](power-bi/index.md) | Native project layout, TMDL policy/composition, annotations, DAX validations and compatibility modes. |
| [Python API](python/index.md) | Public exports, call shapes and result types. |
| [CLI](cli.md) | Commands, options and shared CLI behaviour. |
| [Configuration files](configuration-files/index.md) | Workspace, workflow, build selection and Fabric Environment definitions. |
| [Operation behaviour](operation-behaviour/index.md) | Selection, state changes, outcomes and failure rules. |
| [Incremental loading](incremental-loading.md) | The return contract, the consumer bookmark and source change tracking. |
| [Tracking changes](track-changes.md) | Row-signature change detection (`Comparison columns` / `Comparison exclusions`), `Track changes: true` ended rows, and changing settings in place. |
| [Reading the catalogue](catalogue-tour.md) | The catalogue tables grouped by the question each answers. |
| [Catalogue schema](catalogue-schema.md) | Public `_` tables, columns, types and keys. |
| [Build bundle format](build-bundle-format.md) | Manifest, payload and destination-bound installation handoff. |

For options in your installed CLI version, run:

```bash
weaver <command> --help
```

Unless a page specifies an explicit format version, JSON shapes and catalogue columns document the current release and may change between versions.
