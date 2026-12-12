# Workflows and controlled deployment

Once a development sequence works reliably, you usually want to run that same sequence in a scheduled job — or freeze the planned installation work for a reviewed handoff. A workflow runs a named list of Weaver commands in one Session, reusing connections and Spark contexts across steps. A build bundle freezes the planned work for a specific destination so the installer can run it later without reopening your project source.

These examples use the Landing and Operations project with `workspace-development.yml`. Skip the `PowerBI/Parcel` Build line if your project has no Power BI items.

## Open one Session

```bash
weaver session --workspace-config workspace-development.yml --timings
```

At the `weaver>` prompt, run the normal sequence:

```text
weaver> check
weaver> build --item Lakehouse/Landing --item Warehouse/Operations
weaver> build --item PowerBI/Parcel --bind-data-sources
weaver> load
weaver> test
weaver> health
weaver> exit
```

Source items and Power BI items still run as separate Build calls (and Reports deploy after their model with no Load or Test step). Each command uses the usual syntax and selection rules; the leading `weaver` is optional at the prompt.

A Session targets one physical workspace and reuses open connections, item lookups, OneLake clients and Spark contexts across commands, starting each only when a command needs it. If a command fails, you return to the prompt with earlier completed work still in place. `--timings` prints Fabric access timings when the Session exits.

## Turn the accepted sequence into a workflow

Add a `verify` entry under `workflows` in `workflow.yml`:

```yaml
workflows:
  verify:
    - check
    - build --item Lakehouse/Landing --item Warehouse/Operations
    - build --item PowerBI/Parcel --bind-data-sources
    - load
    - test
    - health
```

```bash
weaver workflow verify --workspace-config workspace-development.yml --timings
```

Weaver parses the steps, resolves the workspace, prints the numbered list and asks once for confirmation before running them in order through one Session. All Load and Test runs share one workflow ID in the catalogue so their records stay grouped together.

An execution error stops the remaining steps without rolling back earlier ones. Test and Health findings don't stop the sequence, but the workflow exits non-zero when it finishes. See [Sessions and execution contexts](sessions-and-hosts.md) and [Workflow behaviour](../../reference/operation-behaviour/workflow.md) for context reuse and continuation details.

For unattended runs, supply credentials and approve the sequence on the command line:

```bash
weaver workflow verify --workspace-config workspace-development.yml --yes --non-interactive
```

`--yes` approves the workflow and its commands, while `--non-interactive` disables prompts, keypress waits and interactive browser sign-in (piping `y` on stdin is not accepted in non-interactive environments). On a desktop or CI runner, authenticate with a service principal or an existing Azure CLI sign-in, and keep secrets in your runner's secret store rather than in project files or bundles. See [Sessions and execution contexts](sessions-and-hosts.md) for credential selection and machine-readable output.

## Keep the lifecycle in Fabric when that is the execution host

Inside a Fabric notebook, you can call `weaver.build()`, `weaver.load()`, `weaver.test()` and `weaver.health()` directly against the notebook's attached workspace, Spark runtime and identity. Pass the catalogue explicitly; creating a `Session` yourself is optional unless you want to share one across calls.

See [Portable execution between desktop and Fabric](portable-execution.md) for storing a project in notebook Resources and running it natively in Fabric. Note that `weaver fabric notebook push` only pushes the notebook definition itself — use Fabric Git when you also want to sync local notebook Resources.

Desktop Lakehouse runs need a matching published Weaver Environment in Fabric, whereas an attached notebook uses its active Spark session (see [Running Python in Fabric](../../lakehouse/runtime.md)). Scheduling, capacity, identity and retries are configured in Fabric.

## Hand off frozen installation work

Use a build bundle when a deployment pipeline should install reviewed work without reopening the project repository:

```text
Check source → plan bundle for destination → review and transfer → Install → Load → Test → Health
```

`weaver build --bundle-only` reads the destination catalogue and inventory, then writes a frozen bundle containing targets, ordered actions, generated payloads and checksums. Because it plans against the target estate, it needs destination access even though it makes no changes. `--bundle-only` cannot be combined with `--dry-run`, and neither mode creates missing Power BI targets the way a normal Build can.

Plan a separate bundle for each destination — changing `workspace-config.yml` later does not retarget an existing bundle. Transfer the full manifest and payload directory unmodified (bundles contain no credentials). `weaver install` verifies the bundle format and checksums and executes the frozen actions without re-reading project source or recalculating impact. If source files, bindings or destination state change, generate a fresh bundle.

If an installation action fails, the actions that depend on it are blocked while independent actions finish; already-applied changes stay in place and nothing from that installation is certified. After installation succeeds, run Load, Test and Health against the installed estate. See [Build bundles and controlled installation](build-bundles.md), [`build`](../../reference/cli/build.md), [`install`](../../reference/cli/install.md) and the [bundle format reference](../../reference/build-bundle-format.md).

For automation, read each command's structured output together with its exit status, keeping stderr for diagnostics. See [JSON output](../../reference/ai-agents.md#json-output) for the commands that emit JSON and their fields.
