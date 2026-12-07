# Power BI requirements and compatibility


## Runtime and service access

Power BI-only deployment needs no Weaver catalogue Warehouse, Lakehouse, Spark session or Fabric Environment. It requires the Weaver Python package, an existing Power BI or Fabric workspace, appropriate licensing or capacity for the model's storage mode, and permissions to create, update and read back the selected models and Reports. (Power BI Desktop alone is not a service deployment target.) A normal Build creates missing selected Power BI items, though the workspace itself must already exist.

Models deploy and read back through Fabric's item-definition APIs, and run DAX queries and refreshes through Power BI APIs. The running account needs permission for each operation and source it touches. DAX validation requires model Read and Build permissions plus the tenant's Execute Queries REST API setting (service principals cannot call Execute Queries on models with RLS or SSO). See [Permissions](../permissions.md) for the full table. Source credentials, gateways and Direct Lake capacity requirements are managed in Fabric as usual.

See [Microsoft's semantic-model creation API](https://learn.microsoft.com/en-us/rest/api/fabric/semanticmodel/items/create-semantic-model) and [licensing reference](https://learn.microsoft.com/en-us/fabric/enterprise/licenses) for platform details.

Running `weaver initialise --semantic-model Parcel --example Parcel` sets up a Power BI-only project with a native model, linked Report and local configuration, without creating a Catalogue Warehouse or Fabric Environment by default. Adding Lakehouse or Warehouse items later introduces the Catalogue and Environment while keeping your existing model and Report files. See the [two operating modes](../../semantic-models/index.md#two-ways-to-use-weaver-with-power-bi).

Whether Weaver runs in Power BI-only mode or Fabric-estate mode depends on whether a Catalogue is configured in `workspace-config.yml`, not on which licence you hold.

## Mode matrix

| Capability | Without a Catalogue | With a Catalogue |
| --- | --- | --- |
| Deploy native model and Report | Supported using configured targets or explicit bindings | Supported; also records installation and certification state |
| Environment-specific names | Workspace configuration sets physical names | Build records the configured physical targets as installed bindings |
| Linked Report | Local model must be selected in the same Build | Selected model, or an already certified installed model for Report-only Build |
| Unrelated authored `byConnection` | Kept as authored; not rewritten | Same |
| Refresh | Explicit model or project selector; no stored Weaver history | Ordered with upstream sources; records `LoadStatus`, `Log` and stale state |
| Policy, custom annotations and composition | Supported (subject to any source-dependent features used) | Supported with managed source metadata |
| DAX Assumptions | File mode with DAX query permissions | File mode or installed with catalogue history |
| DAX versus SQL | File mode (requires Lakehouse or Warehouse source access) | Installed or configured source reconciliation |
| Managed-source table generation | Requires a catalogue and built/loaded source | Build sources first, then generate model tables from managed metadata |
| Lineage, status, history and Health | Not recorded | Recorded for managed and registered objects |
| `--name`, `--stale`, `--reload`, `--ancestors`, `--descendants` | Not available for catalogue-free refresh | Supported via [Load selection](../operation-behaviour/load.md) |

Reports have no Load or Test step — refresh and validate the semantic model instead. Lakehouse/Warehouse items and Power BI items always run in separate Build calls, which a Workflow can run in sequence.

## Native formats and preservation

Native `.SemanticModel` directories must use TMDL (`definition/` with `definition.pbism`); `model.bim` is not supported as an authored base. Deployed readback uses TMSL for verification. Standalone `<Model>.tmdl` files and same-name overlays are supported. Native `.Report` directories must contain `definition.pbir` and either PBIR (`definition/report.json` and `definition/version.json`) or PBIR-Legacy (root `report.json`). `.pbip` files validate their local Report links when present, though they are optional for discovery. Local cache files are ignored.

Weaver preserves native model content that is not modified by policy, overlays, annotations or source mapping, and never edits your local source files during Build. After deploying, Build reads the definition back to verify edits and bindings before certifying. Note that Fabric may normalise some properties on import (which can emit warnings), and redeploying from source can overwrite manual service-side edits to RLS or partitions. Weaver does not provide a separate compiled-TMDL export command.

## Report binding

A same-name model in the local Power BI group takes precedence; otherwise a native `byPath` link resolves the local model (an unresolved `byPath` fails). Unrelated `byConnection` links to external models are kept as authored. For linked Reports, Build rewrites the deployed binding to the target workspace and model IDs without modifying your local files.

A selected model deploys and verifies before its linked Reports. Without a catalogue, a Report-only Build of a linked Report is rejected — include its model in the same Build. With a catalogue, a Report-only Build can bind to an already certified installed model whose recorded binding matches the target and source requirements. Unlinked as-authored Reports can deploy on their own.

Every selected semantic model compiles and deploys on each Build even when unchanged. An unchanged catalogue-backed Report-only Build can skip work, while catalogue-free model and Report Builds always redeploy and verify. A normal Build creates missing selected models and Reports; `--dry-run` and `--bundle-only` require existing targets and never create items.

## Source mapping and connections

`data_sources` maps shared M expression names to `Warehouse/Name` or `Lakehouse/Name`. Repeatable `--data-source Expression=Warehouse/Name` (Python `data_sources=`) overrides configuration for that expression. Logical item targets resolve through selected Build bindings or `targets`; otherwise the typed name addresses the physical item. Expressions named after a logical Lakehouse or Warehouse item resolve through `targets` automatically. Explicit mappings that match no selected shared expression fail.

Supported SQL expressions are rebound to the target endpoint and database while keeping native options and query logic; native Lakehouse connectors update workspace and item IDs where supported. This applies only to typed shared expressions, not arbitrary M expressions or external databases.

`Weaver.Source` names a managed Table or View and records lineage. Tables with an authored partition keep that partition; tables without a partition generate their columns and partition from managed source metadata.

Source expression mapping and credential binding are separate steps. `--bind-data-sources` binds deployed models to existing matching Fabric connections; the caller must own the semantic model and have access to the connection (workspace Contributor alone is not model ownership). Load checks and binds supported connections before refresh as needed. Weaver only binds existing connections — it does not create gateways, credentials or shared connections. Missing or ambiguous connections fail or warn depending on the operation.

See [workspace configuration](../configuration-files/workspace-config.md), [Annotations](annotations.md), [Build](../operation-behaviour/build.md), [Load](../operation-behaviour/load.md) and [DAX validations](validations.md).
