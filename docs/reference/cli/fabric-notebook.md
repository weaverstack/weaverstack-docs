# `weaver fabric notebook`


---

## `weaver fabric notebook`

<!-- BEGIN GENERATED CLI -->

## `weaver fabric notebook push`

### Synopsis

```text
weaver fabric notebook push [-h] [--name NAME] [--description DESCRIPTION] [--json] [--non-interactive] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] [--environment ENVIRONMENT] source
```

### Positional arguments

`source`
: Local .py or .ipynb notebook source.

### Options

`-h, --help`
: show this help message and exit

`--name NAME`
: Fabric display name. Defaults to the filename.

`--description DESCRIPTION`
: No description is provided by the parser.

`--json`
: No description is provided by the parser.

`--non-interactive`
: Do not read stdin, wait for a keypress or open browser sign-in. Missing authorisation or required input is an error.

`--workspace WORKSPACE`
: Fabric Workspace name.

`--workspace-config WORKSPACE_CONFIG`
: Workspace configuration file.

`--environment ENVIRONMENT`
: Fabric Environment name or Workspace/Environment reference.

## `weaver fabric notebook run`

### Synopsis

```text
weaver fabric notebook run [-h] [--lakehouse LAKEHOUSE] [--no-wait] [--timeout TIMEOUT] [--poll-interval POLL_INTERVAL] [--json] [--non-interactive] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] [--environment ENVIRONMENT] [--catalogue CATALOGUE] name
```

### Positional arguments

`name`
: Fabric Notebook display name.

### Options

`-h, --help`
: show this help message and exit

`--lakehouse LAKEHOUSE`
: Default Lakehouse for the run. Defaults to the notebook's own, then to the one Lakehouse target in workspace configuration.

`--no-wait`
: No description is provided by the parser.

`--timeout TIMEOUT`
: No description is provided by the parser.

`--poll-interval POLL_INTERVAL`
: No description is provided by the parser.

`--json`
: No description is provided by the parser.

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

`fabric notebook push` selects a local `.py` or `.ipynb` file and a Fabric workspace. A `.py` input is a Fabric notebook-source export, not an arbitrary Python script. `--name` overrides the filename stem used as the Fabric display name.

`fabric notebook run` selects a deployed notebook by display name. It requires a default Lakehouse and a Fabric Environment, and resolves each one before submitting the job, in this order:

1. the flag: `--lakehouse` names a physical Lakehouse in the command's workspace; `--environment` names an Environment, optionally qualified as `Workspace/Environment`;
2. the notebook's own binding: the default Lakehouse and Environment recorded in its Fabric definition, in whichever workspace that binding names;
3. the workspace configuration: its one Lakehouse target, when it has exactly one, and its `environment`.

Weaver reads the notebook's definition only when at least one flag is missing. When none of the three supplies a Lakehouse or an Environment, the command fails before submission. `--workspace NAME` alone reads `workspace-config.yml` from the current directory when that file names the same workspace; see [workspace resolution](../configuration-files/workspace-config.md#workspace-resolution-and-precedence).

## Execution

### Push

If the named notebook does not exist, `push` creates it and applies `--description` when supplied. If it exists, `push` replaces its notebook definition; it does not update the existing description. Only the `.py` or `.ipynb` definition is transported, not local notebook Resources.

### Run

`run` starts a Spark notebook job with the selected Lakehouse as its default and the selected Environment attached. By default it polls until Fabric reports a terminal result. `--timeout` sets the maximum wait in seconds, and `--poll-interval` sets the polling interval in seconds.

`--no-wait` returns after Fabric accepts the job. It does not report the eventual notebook result.

## Interaction

Neither command asks for destructive confirmation or accepts `--yes`. `--non-interactive` prevents browser sign-in; configured unattended credentials must then be sufficient.

## Output and exit behaviour

By default, `push` reports whether it created or updated the notebook, plus the notebook ID and local source path. `run` reports the status and job URL, and includes the notebook exit value when Fabric returns one.

`--json` writes one result document to stdout. Treat it as command output, not as a versioned schema guarantee.

`push` exits `0` after Fabric creates or updates the definition. `run` exits `0` after a successful waited result or after job acceptance with `--no-wait`. A failed or cancelled waited job, missing item, invalid source, missing Lakehouse or Environment, timeout, authentication error or Fabric error produces a non-zero status.

## Examples

Create or update a notebook definition:

```bash
weaver fabric notebook push notebooks/ParcelRefresh.py \
  --name ParcelRefresh \
  --workspace "Parcel Development"
```

Run it and wait for completion:

```bash
weaver fabric notebook run ParcelRefresh \
  --workspace-config workspace-development.yml \
  --lakehouse ParcelLanding_Dev \
  --timeout 3600 \
  --poll-interval 15
```

---

## Push and run a Fabric notebook

Use the notebook commands to deploy a local `.py` or `.ipynb` definition and start it as a Fabric Spark job. The run receives a default Lakehouse and a Fabric Environment, from the flags, the notebook's own bindings or the workspace configuration.

This route manages the Notebook item itself. It does not Build Weaver documents, publish an Environment or move a local notebook's Resources.

## Prerequisites

- A Fabric workspace containing the default Lakehouse.
- A published Fabric Environment available to the workspace running the notebook.
- A local Fabric notebook-source `.py` export or an `.ipynb` notebook definition.
- Credentials that can create or update Notebook items and start notebook jobs.

Bind the workspace, Lakehouse and Environment in a workspace configuration:

```yaml
workspace: Parcel Operations
catalogue: Warehouse/ParcelCatalogueDev
environment: ParcelRuntime

targets:
  Lakehouse/Landing: ParcelLandingDev
```

The catalogue is not used as the notebook's default Lakehouse. `fabric notebook run` uses `--lakehouse` when supplied, then the default Lakehouse the notebook is bound to in Fabric, then the one configured Lakehouse when the configuration contains exactly one. The Environment follows the same order.

If `ParcelRuntime` does not exist yet or its definition changed, publish it before running the notebook (see [Workspace and environment mappings](../../estate/environments/index.md)).

## Push the notebook definition

A Fabric notebook `.py` export starts with `# Fabric notebook source`, with `# CELL` and `# MARKDOWN` markers dividing cells and `# META` lines holding JSON metadata. Plain Python modules without those markers are not Fabric notebook definitions.

Here is the example notebook at `examples/parcel-notebook/notebooks/ParcelRefresh.py`:

```python
# Fabric notebook source

# METADATA ********************

# META {
# META   "kernel_info": {
# META     "name": "synapse_pyspark"
# META   }
# META }

# MARKDOWN ********************

# # Parcel refresh
#
# This cell is deliberately small so the deployed definition can be smoke-tested.

# CELL ********************

print("Parcel refresh notebook started")

# METADATA ********************

# META {
# META   "language": "python",
# META   "language_group": "synapse_pyspark"
# META }
```

Use a `.py` file exported by Fabric or synced via Fabric Git, or keep `.ipynb` directly (`push` accepts `.ipynb` without conversion).

Push the notebook definition:

```bash
weaver fabric notebook push examples/parcel-notebook/notebooks/ParcelRefresh.py \
  --name ParcelRefresh \
  --description "Refresh parcel landing data" \
  --workspace-config workspace-development.yml
```

Without `--name`, Weaver uses the filename stem as the Fabric display name. If the notebook does not exist yet, Weaver creates it with the optional description; if it already exists, Weaver replaces its definition while keeping the existing description.

`push` uploads only the `.py` or `.ipynb` definition — not local Notebook Resources. If your Weaver project lives inside built-in Resources, sync it with Fabric Git instead (see [Move the project both ways with Fabric Git](../../estate/automation-and-deployment/portable-execution.md#2-move-the-project-both-ways-with-fabric-git)). Put required Python packages in the attached Environment.

The command prints whether the item was created or updated along with its Fabric ID and source path (it deploys the notebook without running it).

## Run and wait for the result

Run the deployed notebook, passing `--lakehouse` when neither the notebook's own binding nor the configuration settles which Lakehouse to use:

```bash
weaver fabric notebook run ParcelRefresh \
  --workspace-config workspace-development.yml \
  --lakehouse ParcelLandingDev \
  --timeout 3600 \
  --poll-interval 15
```

Weaver resolves the Notebook, default Lakehouse and Environment, submits the Spark job, and polls until Fabric reports completion, printing the final status, job URL and any notebook exit value.

`--timeout` only limits how long the CLI waits; it does not cancel the remote Fabric job. If waiting times out, check the job in the Fabric monitoring hub before starting another run.

If the notebook fails or is cancelled in Fabric, the command exits non-zero and prints Fabric's error reason when available.

## Submit without waiting

For an external scheduler that tracks the Fabric job URL itself, pass `--no-wait`:

```bash
weaver fabric notebook run ParcelRefresh \
  --workspace-config workspace-development.yml \
  --lakehouse ParcelLandingDev \
  --no-wait \
  --non-interactive \
  --json
```

With `--no-wait`, exit code `0` means Fabric accepted the job, not that the notebook succeeded — save the returned `job_url` and check completion separately. Configure unattended credentials before running with `--non-interactive`.

## Use an Environment from another workspace

An Environment binding can point to another workspace with `Workspace/Environment`:

```yaml
environment: Shared Runtimes/ParcelRuntime
```

The notebook and default Lakehouse still run in the workspace configured for the command. Your account needs access to both workspaces, and Fabric must allow cross-workspace attachment between them.

See [Session and runtime behaviour](../operation-behaviour/session-runtime.md) for attached-workspace and cross-workspace execution rules.
