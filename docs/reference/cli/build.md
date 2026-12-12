# `weaver build`

Deploy Lakehouse and Warehouse definitions, then native semantic models and Reports, from the same project and workspace configuration. Build changes definitions; use Load to run data work or refresh a model.

<!-- BEGIN GENERATED CLI -->

## Synopsis

```text
weaver build [-h] [--item ITEM[=TARGET]] [--data-source EXPRESSION=KIND/NAME] [--bind-data-sources] [--dry-run] [--bundle-only] [--bundle-path PATH] [--rebuild NAME] [--no-rebuild NAME] [--no-impact NAME] [--build-selection FILE] [--yes] [--concurrency N] [--json] [--non-interactive] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] [--environment ENVIRONMENT] [--catalogue CATALOGUE] [SOURCE]
```

## Positional arguments

`SOURCE`
: Project folder, or an abfss location inside a Fabric session. Defaults to the current directory or Notebook Resources.

## Options

`-h, --help`
: show this help message and exit

`--item ITEM[=TARGET]`
: Weaver item to build. Its physical target comes from workspace configuration; use ITEM=TARGET to supply or override it. Repeat to select multiple items. Naming none builds every configured item.

`--data-source EXPRESSION=KIND/NAME`
: Substitute a shared M source expression with a Warehouse or Lakehouse.

`--bind-data-sources`
: After deploying a semantic model, bind each of its SQL data sources to the connection that reaches it.

`--dry-run`
: Inspect the Build plan without changing target state.

`--bundle-only`
: Create a deployment bundle without installing it.

`--bundle-path PATH`
: Directory to write a bundle created with --bundle-only.

`--rebuild NAME`
: Reset its data, so the next load fills it under the new definition. NAME is a regular expression over whole names: the full identity, such as Lakehouse/Sales/Tables/Sales.Order or Warehouse/Reporting/Sales.Order, or a shorter Tables/Schema.Object, Files/Schema.Object or Schema.Object where that names one object. A lib/ helper is named by its path, such as lib/dates.py. Naming a Prohibit rebuild Table or Folder asks first. Repeat to name more.

`--no-rebuild NAME`
: Keep its data; its new definition still applies (as Prohibit rebuild, for this Build). NAME is written as --rebuild takes it. Repeat to name more.

`--no-impact NAME`
: Its change goes no further; nothing below it is rebuilt, and its build date stays. NAME is written as --rebuild takes it. Repeat to name more.

`--build-selection FILE`
: YAML file with rebuild, no_rebuild and no_impact lists of names, meaning what --rebuild, --no-rebuild and --no-impact mean. They combine with the flags and apply in full each time the file is given. Keep no_impact in the file until a Build with it has succeeded.

`--yes`
: Rebuild the Prohibit rebuild objects --rebuild or a build selection names, without asking.

`--concurrency N`
: Limit total simultaneous execution for this invocation; retain resource limits.

`--json`
: Emit the result as JSON.

`--non-interactive`
: Do not read stdin, wait for a keypress or open browser sign-in. Missing authorisation or required input is an error.

`--workspace WORKSPACE`
: Fabric Workspace name.

`--workspace-config WORKSPACE_CONFIG`
: Workspace configuration file.

`--environment ENVIRONMENT`
: Fabric Environment name or Workspace/Environment reference.

`--catalogue CATALOGUE`
: Where the Weaver catalogue lives, for example Warehouse/Weaver.

<!-- END GENERATED CLI -->

## Responsibility and selection

Build snapshots and validates project source, prepares a destination-bound plan and normally installs it. `SOURCE` defaults to the current directory on a desktop or Notebook Resources in Fabric; Fabric also accepts an `abfss` source.

Repeat `--item ITEM[=TARGET]` for exact logical bindings, item-type selectors or `PowerBI/<project>`. Omission selects configured targets. Explicit binding targets must match the item kind. Build Lakehouse or Warehouse source items and Power BI items in separate calls.

## Execution modes

- Normal Build deploys selected changes and can create missing selected model/Report targets. Selected semantic models deploy/verify even when unchanged; source-item fixed points and catalogue-backed Report-only fixed points differ.
- `--dry-run` reads state and returns the canonical preview without mutations, target creation or a retained bundle. Suitable existing targets are required. The text says, item by item, what is dropped with its data, dropped as a definition only, created, updated or kept by `Prohibit rebuild` or `--no-rebuild`, in the [shared dry-run frame](../cli.md#dry-runs); `--json` gives every action.
- `--bundle-only` retains a frozen executable bundle without installing. `--bundle-path` requires this mode and an absent/empty destination. It does not provision missing targets.

Dry run and bundle-only are mutually exclusive. Install runs a retained bundle without reopening source, replanning or retargeting. `--concurrency N` caps total scheduled actions alongside configured resource limits without editing configuration. `--data-source Expression=Warehouse/Name` overrides supported typed shared-expression mappings; `--bind-data-sources` binds existing connections and does not create credentials.

## Controlling rebuilds and impact

By default, Build rebuilds changed objects and every installed descendant in the selected items. For a single Build, you can override that choice with `--rebuild NAME`, `--no-rebuild NAME`, `--no-impact NAME`, or a YAML `--build-selection FILE` containing `rebuild`, `no_rebuild` and `no_impact` lists:

- `--rebuild` resets matched objects even when unchanged or marked `Prohibit rebuild` (prompting unless `--yes` is passed; `--non-interactive` and `--json` require `--yes`).
- `--no-rebuild` keeps existing data, Delta history and Bookmark while updating procedures, modules, validations and metadata in place, refusing incompatible declared shape or key changes before work starts.
- `--no-impact` stops a changed or rebuilt object from impacting its readers and preserves its build date (ignored if an ancestor's change reaches it).

In `--bundle-only` mode, the resolved directives are frozen into the bundle. See [Build behaviour](../operation-behaviour/build.md#directives) for the complete decision table and refusal rules.

## Interaction and outcomes

Interactive source-discovery, metadata, identity and graph errors can offer edit-and-retry within the Session. Configuration and service failures are not retried. JSON and non-interactive runs make one attempt. Installation is not an operation-wide transaction; earlier physical and current-state changes can remain after failure.

Human output shows selection and action outcomes, warnings and retained bundle or report paths as applicable. JSON emits the result, including preview details in dry-run mode. CLI exit is `0` for a succeeded result, `1` for failed operations or results, and `2` for parser usage errors.

## Examples

```bash
weaver build . --item Warehouse/Operations --workspace-config workspace-dev.yml
weaver build . --item PowerBI/Parcel --dry-run --workspace-config workspace-dev.yml
weaver build . --item Warehouse/Operations --no-rebuild Parcel.StatusEvent --no-impact Parcel.StatusEvent --workspace-config workspace-dev.yml
weaver build . --item Warehouse/Operations --build-selection build-selection.yml --dry-run --workspace-config workspace-dev.yml
weaver build . --item PowerBI/Parcel --concurrency 2 --workspace-config workspace-dev.yml
weaver build . --item Warehouse/Operations --bundle-only --bundle-path ./dist/parcel-bundle --workspace-config workspace-dev.yml
```

Use [Build behaviour](../operation-behaviour/build.md) for reconciliation, protection and failure rules, [shared selection](../operation-behaviour/shared-selection-and-identity.md) for selection syntax and [Power BI requirements](../power-bi/requirements-and-compatibility.md) for modes and bindings.

## Build source items, then models and Reports

For a project containing `Warehouse/Operations` and `PowerBI/Parcel`, with both configured:

```bash
weaver build . --item Warehouse/Operations --workspace-config workspace-config.yml
weaver build . --item PowerBI/Parcel --workspace-config workspace-config.yml
```

The first call installs source definitions. The second can read their metadata, deploys the model before its linked Report, and registers them in the same catalogue. Source-data and Power BI definitions use separate Build calls; a workflow can sequence both. See [Connect a semantic model to source data](../../semantic-models/managed-sources.md).
