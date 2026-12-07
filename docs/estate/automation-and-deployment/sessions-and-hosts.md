---
meta_title: Microsoft Fabric automation | Weaver docs
description: Automate Weaver build, load, test and health operations across Microsoft Fabric from desktop runners or Fabric-hosted processes.
social_title: Microsoft Fabric automation with Weaver
image_alt: Weaver logo.
schema_type: TechArticle
breadcrumbs:
  - name: Weaver documentation
    url: https://docs.weaverstack.dev/
  - name: Workflows and controlled deployment
    url: https://docs.weaverstack.dev/estate/automation-and-deployment/
  - name: Microsoft Fabric automation
    url: https://docs.weaverstack.dev/estate/automation-and-deployment/sessions-and-hosts/
---

# Sessions and execution contexts

Every Weaver operation talks to Fabric through a Session, and where Weaver runs determines how that Session authenticates and connects to Spark, SQL and OneLake. Moving an interactive desktop command into an unattended job means deciding three things: where Weaver runs, how it authenticates without prompts, and what output your job reads. [Workflows and controlled deployment](index.md) shows the commands; this page covers the execution model behind them.

## The host supplies the execution context

The same Build, Load, Test and Health operations work from a desktop CLI or Python inside Fabric, with the host supplying the underlying connections:

| Context | Workspace and identity | Spark and data access |
| --- | --- | --- |
| Desktop or external runner | Resolves the configured Fabric workspace and uses the desktop credential chain. | Uses Fabric REST APIs, OneLake and Warehouse SQL endpoints. Lakehouse Python and Spark SQL start a remote Spark session (over Livy) in the target workspace and need a published Weaver Environment. Spark-backed Build checks runtime compatibility before making changes. |
| Fabric notebook targeting its own workspace | Uses the notebook's attached workspace and identity. | Uses the active Spark session, notebook storage context and Fabric-hosted item lookups. Desktop credentials are not used. |
| Fabric notebook targeting another workspace | Authenticates to the target workspace independently. | Acquires connections for the target workspace rather than reusing the notebook's attached Lakehouse or identity. |

A Session is bound to one physical workspace. If the current host cannot provide a capability an operation needs, the operation fails rather than falling back to local execution or switching workspaces.

Standalone Power BI deployment, refresh and file-mode DAX validation only need Power BI REST and query access — no catalogue or Spark runtime — and return reports directly without writing history to a catalogue.

For hosted Spark runs from a desktop or CI runner, publish the same Weaver release into the Fabric Environment (see [Running Python in Fabric](../../lakehouse/runtime.md)).

## A Session reuses acquired capabilities

A standalone command creates a Session and closes it when finished. When you pass one Session across several operations — in `weaver session`, a workflow, or your own Python code — that Session stays open until you close it, and only closes the resources it opened.

Capabilities (authentication, workspace and item lookups, Warehouse connections, OneLake access and Spark sessions) are acquired lazily when an operation actually needs them — a Warehouse-only command never starts Spark. Once a healthy connection or Spark session is open, later commands in the same workspace reuse it, and concurrent requests share the same acquisition.

A failed query or validation does not tear down a healthy connection. If a remote session itself fails, later operations can reacquire it up to a retry limit. Closing the Session releases only the capabilities that were opened.

## A Workflow orders ordinary commands

A Workflow is a named list of standard Weaver commands that run in order:

```text
Build → Load → Test → Health
```

Each entry runs with its normal options, selection rules and failure behaviour inside one Session and workspace configuration. For mixed estates, put the source-item Build and Power BI Build as separate entries in the list. Weaver may warm up the capabilities needed across the sequence up front, and all Load and Test runs inside the workflow share one workflow ID in the catalogue so their records stay correlated.

In Python, `with weaver.workflow():` provides the same context: operations inside the block automatically share the workflow's Session, configuration and workflow ID, while your Python code controls ordering and handles each returned report. See [Workflows](../../reference/python/session.md#workflows).

### Failure and partial state { #composition-does-not-create-a-transaction }

Commands run one at a time with no rollback across the sequence. An execution error (such as a failed query, connection error or Build failure) stops the remaining commands while leaving earlier completed work in place. Test and Health findings do not stop the sequence, but cause the workflow to exit non-zero once all steps finish.

After a failure, fix the step that failed and rerun against the remaining state. See [Fault tolerance](../recovery/fault-tolerance.md) for partial state, [Workflow behaviour](../../reference/operation-behaviour/workflow.md) for the file format and continuation rules, and [Session and runtime behaviour](../../reference/operation-behaviour/session-runtime.md) for host and capability details.

## Make unattended policy explicit

Unattended mode and destructive confirmation are two separate flags:

- `--non-interactive` disables stdin prompts, keypress waits and browser sign-in, turning any missing input or approval into an error.
- `--yes` approves the planned destinations or workflow sequence without changing credentials or interaction mode.

An unattended job that may modify or clear state needs both flags. Keep workspace configuration, item selections and bundle artifacts in version control so the scope you approve matches what the job actually runs.

For a workflow, approving the workflow passes approval down to its entries, while `--non-interactive` can only get stricter inside the sequence. See the [CLI reference](../../reference/cli.md) for which commands accept each flag.

## Supply credentials before the job starts

On a desktop or CI runner, Weaver tries a configured service principal first, then an existing Azure CLI sign-in, and (in interactive runs only) browser sign-in.

Keep service-principal secrets and certificates in your runner's secret store — never in project files, workflows, command arguments or bundles. The account also needs the Fabric, SQL and OneLake permissions required by the commands you run (see [Permissions](../../reference/permissions.md)).

Inside a Fabric notebook targeting its own workspace, the notebook's identity is used automatically and desktop credential environment variables are ignored. Targeting another workspace from a notebook authenticates independently.

Run `weaver doctor` in the same runner and interaction mode to separate credential or network issues from pipeline failures. See [Session and runtime behaviour](../../reference/operation-behaviour/session-runtime.md) for the full credential rules.

## Treat machine-readable output as the automation interface

When automating commands that support `--json`:

1. Read stdout as the command's JSON output.
2. Keep stderr separate for authentication, configuration and host diagnostics.
3. Fail the job on a non-zero exit code.
4. Check the specific JSON fields your job uses rather than parsing formatted terminal output.

Not every command emits JSON, and each command has its own output shape. A workflow gives you ordered execution and an exit code; if you need structured JSON from a specific step, invoke that command directly with `--json`. See [JSON output](../../reference/ai-agents.md#json-output) for the exact fields, streaming behaviour and exit codes.
