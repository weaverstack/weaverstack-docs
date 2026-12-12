# Workspace configuration

A workspace configuration binds logical Weaver items to physical Fabric items. It also selects the catalogue, optional Spark runtime and optional Mirror source used in that estate.

## File and discovery

The conventional filename is exactly `workspace-config.yml`. Automatic discovery checks only the process's current working directory. It does not search parent directories, inspect the Build source path or try other filenames.

`--workspace-config PATH` selects that file instead of the discovered file. The path may name any file; its basename has no semantic meaning.

The file must contain one YAML mapping. An empty document, YAML `null` and a mapping without `workspace` all fail because `workspace` is required.

## Complete shape

```yaml
workspace: Parcel Operations
catalogue: Warehouse/ParcelCatalogueDev
environment: Platform Runtimes/ParcelRuntime
mirror: Warehouse/ParcelCatalogue

execution:
  build:
    warehouse_concurrency: 4
    spark_concurrency: 4
    onelake_concurrency: 8
    shortcut_concurrency: 2
  run:
    spark_concurrency: 4
    warehouse_concurrency: 4

targets:
  Lakehouse/Landing: ParcelLandingDev
  Warehouse/Operations:
    name: ParcelOperationsDev
```

The top-level keys listed below are accepted. Unknown keys are rejected at the top level and inside `execution` or a target mapping. The retired top-level keys `lakehouses` and `warehouses` are rejected; use `targets`.

## Top-level keys

| Key | Shape | Required | Default | Meaning and restrictions |
| --- | --- | --- | --- | --- |
| `workspace` | non-empty string | yes | — | Fabric workspace in which the workload, catalogue and targets are resolved. Fabric-name validation applies. |
| `catalogue` | `Warehouse/Name` | no | unset | Warehouse holding the Weaver catalogue. The kind must be the literal `Warehouse`; a workspace-qualified value is not accepted here. |
| `environment` | `Environment` or `Workspace/Environment` | no | unset | Published Fabric Environment attached to Spark work. A qualified reference may select an Environment owned by another workspace. This key does not create or publish it. |
| `mirror` | `Warehouse/Name` or `Workspace/Warehouse/Name` | no | unset | Source catalogue for Mirror and mirrored-state reads. The qualified form names a catalogue in another workspace. |
| `catalogue_dashboard` | non-empty string | no | unset | Fabric item name `weaver catalogue-dashboard` deploys and exports when `--name` is not given. Fabric-name validation applies. |
| `execution` | mapping | no | build/run defaults below | Workspace-level resource limits. |
| `data_sources` | mapping | no | `{}` | Shared M expression name to typed `Warehouse/Name` or `Lakehouse/Name`; explicit Build mappings override the same expression. |
| `targets` | mapping from logical item to target declaration | no | `{}` | Build and Mirror destination bindings. An operation that needs an absent binding fails when resolving that item. |

`workspace`, Environment components, catalogue names and physical target names use Fabric-name validation. Leading and trailing whitespace is removed. A name must not be empty, consist only of dots, or contain `/`, `\\`, `:`, `*`, `?`, `"`, `<`, `>` or `|`. The `/` characters shown in catalogue and Environment references are separators between validated components.

### `execution`

```yaml
execution:
  build:
    warehouse_concurrency: 4
    spark_concurrency: 4
    onelake_concurrency: 8
    shortcut_concurrency: 2
  run:
    spark_concurrency: 4
    warehouse_concurrency: 4
```

These are defaults, not required project settings. Omitted groups and keys keep their defaults. Each value must be a positive integer; booleans are rejected. Only the `build` and `run` groups and the keys shown above are accepted. Build limits also govern physical Wipe and Mirror actions. Warehouse limits apply per Warehouse, Spark limits share a single application rather than provisioning separate clusters, and OneLake and shortcut limits apply to their respective actions rather than every nested HTTP request.

Build, Load and Test also accept `--concurrency N` (or `concurrency=N` in Python) to cap total scheduled actions or nodes for that call while keeping resource limits and dependency order intact. Omitting it keeps the configured defaults. The flag does not rewrite configuration or retarget a retained bundle. Source and file Tests run serially by default and use the scheduler when an explicit concurrency is supplied. The retired `execution.parallel_workers` key is rejected.

### `data_sources`

```yaml
data_sources:
  ParcelSource: Warehouse/Operations
```

Keys are exact shared M expression names, non-empty with no surrounding whitespace. Values are typed Lakehouse or Warehouse item names; unsupported types, malformed identities and duplicate explicit mappings fail. Logical items resolve through selected Build bindings or configured targets; otherwise the typed name addresses a physical source. Explicit `--data-source ParcelSource=Warehouse/Other` overrides configuration. An explicit mapping that reaches no selected model expression fails. This performs typed source substitution without arbitrary M rewriting or credential creation. See [Power BI source mapping](../power-bi/requirements-and-compatibility.md#source-mapping-and-connections).

### `targets`

Each key is an exact logical item identity:

```text
Lakehouse/Name
Warehouse/Name
SemanticModel/Name
Report/Name
```

Each value has one of two shapes:

```yaml
# Short form
Lakehouse/Landing: ParcelLandingDev

# Long form
Warehouse/Operations:
  name: ParcelOperationsDev
```

The short-form string and long-form `name` are physical Fabric item names, not typed target references. The logical key supplies the Lakehouse, Warehouse, SemanticModel or Report kind. The long form accepts only required `name`; nested execution settings are rejected.

For example:

```yaml
workspace: Parcel BI Development
targets:
  SemanticModel/Parcel: Parcel_Dev
  Report/Parcel: Parcel_Report_Dev
```

No catalogue or Environment is required for this Power BI deployment configuration. Explicit catalogue-free model refresh and source or file Tests resolve configured names or fall back to the logical model or item name. Build uses configured or explicit destinations and requires a binding for each selected item; refresh fallback does not apply to Build. Reports have no Load or Test steps.

`targets` may be absent or empty. Two logical items may parse with the same physical name, but one Build or Mirror cannot install two ordinary items of the same kind into one destination.

## What each binding controls

- `workspace` chooses the Fabric workspace context.
- `catalogue` is a separate Warehouse binding for installed definitions and operational state. It is never an implicit target for a logical Warehouse.
- `targets` supplies physical destinations to Build and Mirror. Build records the settled bindings in the catalogue.
- Catalogue-backed Load, Test and Health read installed bindings, not replacement targets from configuration. Catalogue-free refresh and source or file Test instead use configured target resolution.
- `environment` selects a published runtime for Spark work. It is neither a target nor a publication instruction.
- `mirror` identifies a source catalogue. Loading the configuration neither reads that catalogue nor runs Mirror.

## Workspace resolution and precedence

A Python operation resolves its base workspace in this order:

1. an explicit `workspace_config`, or an explicit `workspace` (with the discovered file's settings when that file names the same workspace);
2. the active workflow's configuration, when the operation runs on the workflow's Session; otherwise the Workspace of a supplied Session;
3. `workspace-config.yml` in the current working directory;
4. the current Fabric notebook's workspace;
5. an error naming what is missing.

A CLI command follows steps 1, 3 and 5. It has no notebook step, and outside `weaver session` and `weaver workflow` it has no Session to inherit.

Key resolution rules:

- `workspace_config` / `--workspace-config FILE` loads `FILE` and bypasses automatic discovery.
- `workspace` / `--workspace NAME` without a configuration file reads `workspace-config.yml` in the current working directory when that file's `workspace` is exactly `NAME`, and uses its catalogue, Environment, Mirror source, execution settings and targets. When the file names another workspace, or there is no file, the result is a workspace with none of these configured.
- Supplying both uses the file as the base and replaces only its `workspace` value.
- Explicit `catalogue` / `--catalogue` and `environment` / `--environment` values replace the corresponding value on whichever base won, including a Session's or workflow's.
- In Python, naming the Session's own workspace keeps the Session's configuration. Naming another workspace or a configuration file resolves that instead.
- A discovered file is considered before Fabric notebook context. Discovery is not based on the project directory passed to `build SOURCE`.
- Notebook context supplies the workspace name only, never a catalogue, Environment or targets.

Inside `weaver session` and `weaver workflow`, the Session's workspace is fixed. A command's `--workspace` or `--workspace-config` must name that workspace, or it is refused; only the name is read from such a file, and the Session's configuration stays. `--catalogue` and `--environment` apply to that command alone.

`weaver.workflow()` takes the same arguments as these steps. For its operations it can also replace `mirror` and `catalogue_dashboard`, change individual `execution` limits, and change individual `targets` and `data_sources` entries. See [Session and workspace helpers](../python/session.md#workflow-configuration).

Health has no Environment argument because it executes no authored Spark work. Check reads project source locally and does not resolve this configuration.

## Configuration selection

Development and production are ordinary files selected by path. Their filenames and suffixes have no recognised meaning.

```yaml title="workspace-production.yml"
workspace: Parcel Operations
catalogue: Warehouse/ParcelCatalogue
targets:
  Lakehouse/Landing: ParcelLanding
  Warehouse/Operations: ParcelOperations
```

```yaml title="workspace-development.yml"
workspace: Parcel Operations
catalogue: Warehouse/ParcelCatalogueDev
mirror: Warehouse/ParcelCatalogue
targets:
  Lakehouse/Landing: ParcelLandingDev
  Warehouse/Operations: ParcelOperationsDev
```

```bash
weaver build . --workspace-config workspace-development.yml
weaver load --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
```

Both files bind the same logical items. Selecting a file changes the physical estate addressed by the operation; it does not rename the project, items or documents.

## Mirror source and destination resolution

Mirror resolves its two catalogue roles separately:

1. source: explicit `--mirror`, then configured `mirror`, then configured `catalogue`;
2. destination: explicit `--catalogue`, otherwise configured `catalogue` only when a configured `mirror` is present.

A configuration containing only `catalogue` therefore describes a possible source estate, not an inferred destination. The destination must be supplied separately. A configuration containing both uses `mirror` as the source and `catalogue` as the destination.

The destination catalogue is in the selected `workspace`. The source may be too, as a distinct Warehouse, or it may be in another workspace, such as `Production/Warehouse/ParcelCatalogue`; from there Mirror selects only Lakehouse items. Destination targets belong to the selected workspace because target declarations carry names, not workspace qualifiers. See [Mirror behaviour](../operation-behaviour/mirror.md#source-and-destination).

In the development example above, the source catalogue, destination catalogue and destination targets all belong to `Parcel Operations`.

## Validation boundary

Configuration loading validates YAML shape, accepted keys, logical item syntax, reference syntax, Fabric names and positive concurrency values. It does not contact Fabric. Existence, item kind, permissions, Environment publication state and catalogue compatibility are checked only by operations that use those references.

Operation-specific requirements remain separate:

- catalogue-backed operations require a resolved `catalogue`;
- Build and Mirror require a destination binding for each selected item unless `ITEM=TARGET` supplies it;
- Build with no `--item` requires at least one configured target;
- Mirror applies the source/destination rules above;
- remote runtime work may require a published Environment.

See [Fabric Environment definition](fabric-environment.md), [Shared selection and identity](../operation-behaviour/shared-selection-and-identity.md) and the individual [operation behaviour](../operation-behaviour/index.md) pages.
