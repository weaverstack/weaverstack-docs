# Workspace and environment mappings

Development and production usually need the same project in different destinations, not separate copies of its SQL, Python and model definitions. A workspace configuration maps the project's logical item names to a physical workspace, catalogue and targets. Selecting another file changes where the same source is installed.

These settings have different jobs. The workspace configuration selects the deployment destination; its Environment binding selects a published runtime for Spark's Python packages. A model's native data connections are configured separately from its deployment target name.

## Bind the project to Fabric

Continue the [Landing → Operations connection](../connected-items/index.md). Copy its `workspace-config.yml` to `workspace-development.yml`; it should look like this:

```yaml title="workspace-development.yml"
workspace: Parcel Development
catalogue: Warehouse/Catalogue
environment: Weaver
targets:
  Lakehouse/Landing: Landing
  Warehouse/Operations: Operations
```

`Lakehouse/Landing` and `Warehouse/Operations` are the logical identities your source uses. Name the file on each command:

```bash
weaver check
weaver build --item Lakehouse/Landing --item Warehouse/Operations --workspace-config workspace-development.yml
weaver load --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

The logical Shortcut has no Load, but the additional Operations LakehouseCurrentStatus Table does. Item-wide Load orders selected source work across the boundary. Test runs the generated Lakehouse and Warehouse validations; they remain beside their original pipelines.

Build reads `targets` and records settled physical bindings. Catalogue-backed Load, Test and Health use those recorded bindings. After editing `targets`, run Build to install the intended bindings; see [Build behaviour](../../reference/operation-behaviour/build.md) for existing-target and replacement rules.

Weaver automatically picks up `workspace-config.yml` only when it sits in your current working directory. Any other filename — such as `workspace-development.yml` — must be passed with `--workspace-config`; the filename itself has no special meaning to Weaver. See [Workspace configuration](../../reference/configuration-files/workspace-config.md) for all keys and precedence rules.

## Keep development and production bindings separate

Use a second configuration file to deploy the same Landing and Operations project to another workspace:

```yaml title="workspace-production.yml"
workspace: Parcel Production
catalogue: Warehouse/ParcelCatalogue
environment: WeaverProduction
targets:
  Lakehouse/Landing: ParcelLanding
  Warehouse/Operations: ParcelOperations
```

Create existing catalogue and item targets plus a published Environment in that second workspace (use disposable workspaces for both while trying these examples). Re-run the same commands with `--workspace-config workspace-production.yml` — your logical Shortcut still refers to `Lakehouse/Landing/Tables/Parcel.Event` without naming the production Lakehouse directly. Use `workspace-development.yml` again for the Health and development guides that follow.

### A model and Report variation

Add the native model and linked Report to the same project:

```bash
weaver initialise --workspace "Parcel Development" --project-folder . --semantic-model Parcel --example Parcel
```

Initialise adds the inline `Parcel` model and Report alongside `ParcelLakehouse` and `ParcelWarehouse` (which read Landing's and Operations' `CurrentStatus` sources; see [Managed sources](../../semantic-models/managed-sources.md) for their connection setup).

Initialise appends the new targets to `workspace-config.yml`. Copy those bindings into `workspace-development.yml`:

```yaml title="Add under targets in workspace-development.yml"
  SemanticModel/Parcel: Parcel
  Report/Parcel: Parcel
  SemanticModel/ParcelLakehouse: ParcelLakehouse
  SemanticModel/ParcelWarehouse: ParcelWarehouse
```

And add the matching destinations to `workspace-production.yml`:

```yaml title="Add under targets in workspace-production.yml"
  SemanticModel/Parcel: Parcel_Production
  Report/Parcel: Parcel_Report_Production
  SemanticModel/ParcelLakehouse: ParcelLakehouse_Production
  SemanticModel/ParcelWarehouse: ParcelWarehouse_Production
```

Both workspaces need existing catalogue and data targets, Power BI item permissions, and an existing SQL cloud connection for the source-backed Import models (Weaver does not create credentials).

Run the lifecycle against `workspace-development.yml`, then repeat with `workspace-production.yml`:

```bash
weaver check
weaver build --item Lakehouse/Landing --item Warehouse/Operations --workspace-config workspace-development.yml
weaver build --item PowerBI/Parcel --bind-data-sources --workspace-config workspace-development.yml
weaver load --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

Data items and Power BI items run as separate Builds. The inline model and linked Report are independent of the data items, while `ParcelLakehouse` and `ParcelWarehouse` refresh after their upstream sources during Load. Reports have no Load or Test step.

## Keep destination names separate from native sources

`targets` chooses where items deploy. `Weaver.Source` declares a model's logical source so Build resolves its connector and metadata. Optional `data_sources` mappings let you override which physical source a logical reference reads without editing your TMDL files (they do not rewrite arbitrary M queries or grant SQL access).

`--bind-data-sources` binds to an existing matching connection in Fabric, and `--data-source` overrides configured mappings on the command line. See [Managed sources](../../semantic-models/managed-sources.md#1-configure-destination-and-source-separately) for the full setup.

After loading, check the refreshes and open **lineage view** in each workspace to verify that each Report points to the model in its own workspace (see [Development and production Reports](../../reports/environments.md)). Any unrelated `byConnection` pointing to an external model stays untouched.

## Apply the mapping to Lakehouses and runtime

Lakehouse targets use the same logical-to-physical mapping, so your code keeps naming `Lakehouse/Landing` regardless of the physical name in each workspace.

The `environment` key points Spark work to an existing published Fabric Environment (it does not create or publish one). Desktop Lakehouse Build, Load and Test (including Spark SQL) need a matching published Weaver Environment, and Build checks compatibility before making changes. Warehouse-only T-SQL and standalone Power BI work do not need Spark. See [Running Python in Fabric](../../lakehouse/runtime.md) for publishing Environments and running inside notebooks.

A `mirror` key points to a source catalogue for [Mirror](../mirror/index.md). Use Mirror when you want to reset a development workspace to a fresh baseline, and [The development cycle](../development-cycle.md) for day-to-day edits.

Next, see [Catalogue and Health](../catalogue-and-health/index.md) to inspect what was installed and what ran, or [Logical and physical items](logical-and-physical-items.md) for how logical names map to Fabric items.
