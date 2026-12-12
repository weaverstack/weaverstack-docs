# CLI reference

```text
weaver [--version] command ...
```

Run `weaver <command> --help` for the exact options in the installed version. This page records command responsibility, shared interaction and status semantics, and the selection grammar that differs between commands. [JSON output](ai-agents.md#json-output) records the current JSON documents.

## Commands

| Command | Purpose |
| --- | --- |
| [`session`](cli/session.md) | Run lifecycle commands in one persistent Session. |
| [`workflow NAME`](cli/workflow.md) | Run a named sequence from `workflow.yml` in one Session. |
| [`initialise`](cli/initialise.md) | Create or adopt named Fabric items and write a project. The `initialize` spelling is also accepted. |
| [`doctor`](cli/doctor.md) | Check authentication and Fabric connectivity for a named workspace without reading a project. |
| [`check [PROJECT_FOLDER]`](cli/check.md) | Parse and validate a project without contacting Fabric. |
| [`build [SOURCE]`](cli/build.md) | Build project structure into selected logical items and install it, unless bundle-only mode is selected. |
| [`install BUNDLE`](cli/install.md) | Install a previously built bundle directory or `.weaver.zip` archive. |
| [`load [ITEM ...]`](cli/load.md) | Run installed loadable objects for the selected logical items. |
| [`test [ITEM ...]`](cli/test.md) | Run installed Tests and Assumptions for the selected logical items. |
| [`health`](cli/health.md) | Report load, test and build health for installed items. |
| [`execute ENGINE ITEM`](cli/execute.md) | Run T-SQL, Spark SQL, Python or DAX against one item, recording nothing. |
| [`wipe [TARGET ...]`](cli/wipe.md) | Empty physical source items/reset semantic definitions, with the settled catalogue disposition. |
| [`unbind TARGET ...`](cli/unbind.md) | Remove catalogue claims without changing physical items. |
| [`mirror`](cli/mirror.md) | Fork another catalogue's installed estate into the current workspace's catalogue. |
| [`catalogue-dashboard`](cli/catalogue-dashboard.md) | Deploy or update the Catalogue Dashboard over one or more catalogues, or `export` its pages as static HTML. |
| [`fabric environment publish`](cli/fabric-environment.md) | Publish Weaver into a Fabric Environment. |
| [`fabric notebook push`](cli/fabric-notebook.md) | Create or update a Fabric notebook definition. |
| [`fabric notebook run`](cli/fabric-notebook.md) | Run a deployed Fabric notebook. |
| [`fabric capacity`](cli/fabric-capacity.md) | Resume, suspend or report a Fabric capacity. |

## Workspace options

Lifecycle commands accept the applicable subset of:

```text
--workspace NAME
--workspace-config PATH
--catalogue Warehouse/Name
--environment Environment
--environment Workspace/Environment
```

Explicit command-line values override values from workspace configuration. Without `--workspace-config`, project commands read `workspace-config.yml` in the current directory when no workspace is named, or when `--workspace` names the same workspace as the file; a file naming another workspace is ignored. A workspace inherited from `weaver session` takes precedence over that file.

A typical configuration is:

```yaml
workspace: Parcel Development
environment: Weaver
catalogue: Warehouse/Catalogue

targets:
  Lakehouse/Landing: Landing_Dev
  Warehouse/Operations:
    name: Operations_Dev
```

`workspace` is the only required key. `targets` may be absent. Build reads configured/explicit bindings. Catalogue-backed Load/Test/Health read installed bindings; catalogue-free refresh and source/file Test use configured targets or logical names. See [workspace configuration](configuration-files/workspace-config.md) for `execution.build`, `execution.run` and source mappings.

## Item and target selection

The nouns are deliberate:

- An **item** is a logical identity such as `Warehouse/Operations`.
- A **target** is a physical Fabric item such as `Warehouse/Operations_Dev`.

Build selects logical items with a repeatable option because its positional argument is the source:

```bash
weaver build ./parcel-ops \
  --item Lakehouse/Landing \
  --item Warehouse/Operations=Warehouse/Operations_Dev
```

`ITEM=TARGET` supplies or overrides the physical binding. The two sides must have the same kind. Naming no `--item` builds every configured item.

Load and test select logical items positionally. In catalogue mode naming none selects installed items (Reports excluded). Catalogue-free Load requires explicit semantic models/project selectors; catalogue-free Test reads project validations:

```bash
weaver load Lakehouse/Landing Warehouse/Operations
weaver test Warehouse/Operations
weaver load
```

Health uses repeatable `--item` options. Wipe selects physical targets positionally:

```bash
weaver health --item Warehouse/Operations
weaver wipe Warehouse/Operations_Dev --dry-run
```

## Interaction and automation

`--non-interactive` means the invocation must not wait for input, offer retry prompts or open browser sign-in. It does not approve destructive work.

`--yes` authorises an action that would otherwise require confirmation. An unattended destructive command needs both:

```bash
weaver wipe Warehouse/Operations_Dev \
  --workspace "Parcel Development" \
  --non-interactive \
  --yes
```

Commands that accept `--json` emit one JSON document to stdout and do not prompt. Output fields and version guarantees are command-specific; do not infer a stable schema from one example.

## Build and install

The normal build plans and installs in one command:

```bash
weaver build
```

For a split handoff, retain the bundle and install it later:

```bash
weaver build \
  --bundle-only \
  --bundle-path ./dist/parcel-bundle

weaver install ./dist/parcel-bundle
```

`weaver install` executes the bundle against its frozen workspace, targets and runtime without reopening project source or replanning. `weaver build --dry-run` previews changes without keeping a bundle on disk and requires existing targets. Use `--rebuild`, `--no-rebuild`, `--no-impact` or `--build-selection FILE` to control which objects within the selected items are reset, updated in place or stop downstream impact (`--yes` confirms overriding `Prohibit rebuild`). Build, Load and Test all accept `--concurrency N` as a total cap on top of configured resource limits. See [Shared selection](operation-behaviour/shared-selection-and-identity.md) for item and Power BI selectors.

## Load, test and health selection

`load --name` accepts repeatable case-insensitive regular expressions matching full object names. Without `--ancestors` or `--descendants`, it runs only the matching objects, still in dependency order; with either flag, expansion starts from the matched seeds and stays inside the requested items. In a Lakehouse, qualify ambiguous names as `Tables/Schema.Object` or `Files/Schema.Object`; in a Warehouse, use `Schema.Object`.

`load --stale` selects objects whose Load health is not Green (`--as-of` adjusts the freshness cutoff and requires `--stale`). `--reload` empties and reloads each selected Table and cannot be combined with `--stale`. `--dry-run` prints the plan without executing it.

`test` accepts repeatable regex `--name` patterns and repeatable `--file` paths, directories or globs, which can be combined. Passing `--file` (or running without a catalogue) runs in file mode without recording catalogue history; `--source` sets the project folder. See [Test behaviour](operation-behaviour/test.md).

`health --as-of DATETIME` sets the freshness timestamp (must include a time zone), and `--no-inventory` skips the physical inventory check. Health exits `0` for Green and `1` for Amber or Red.

## Destructive commands

`wipe --dry-run` prints the planned deletions without changing anything. Naming source targets with a configured catalogue empties both the targets and that catalogue by default; `--unbind` keeps the catalogue while still emptying the targets. A semantic-model-only Wipe resets the selected model definitions and removes their catalogue claims without emptying the catalogue. Reports cannot be wiped. Standalone `unbind` removes catalogue claims only, leaving physical items untouched. Running `wipe` with no targets empties the items recorded in the catalogue (when configuration still binds those same targets). See [Wipe behaviour](operation-behaviour/wipe.md).

`mirror` also empties destination items. Preview it with `mirror --dry-run`, and require `--yes` for unattended execution. The source catalogue is read before Weaver changes the destination, and the settled plan names the destination items it will empty.

## Shared CLI behaviour

Command-specific flags live on each command's reference page, and JSON result fields are listed in [JSON output](ai-agents.md#json-output). The sections below cover the behaviour shared across CLI commands.

## Parsing and help

Argument parsing runs before any operation starts, rejecting unknown commands or options, missing values or conflicting flags with a non-zero exit code.

Running bare `weaver` or passing `--help` prints usage text and exits `0`. `weaver workflow` and `weaver session` use the same parser: a workflow validates every entry before running the first one, and an interactive Session returns to the prompt after help, usage errors or failed commands.

## Interactive and non-interactive input

Commands only prompt when stdin is an interactive terminal and `--non-interactive` is not set (piped stdin is never treated as interactive confirmation).

`--non-interactive` disables stdin prompts, retry waits and interactive browser sign-in, turning any missing required input or confirmation into an error. It does not choose credentials or approve destructive actions.

Some interactive commands offer an edit-and-retry prompt after a source error. Non-interactive and `--json` runs always make a single attempt.

`weaver session` is interactive and does not accept `--non-interactive`. When fed a non-terminal stream, it executes lines until EOF without automatically approving destructive commands.

## Destructive authorisation

`--yes` supplies the confirmation a destructive or workflow command would otherwise prompt for. It does not enable `--non-interactive`, select credentials or bypass validation errors.

Before changing anything, a destructive command prints the scope it will affect and asks for confirmation. Declining changes nothing. When no interactive prompt is available, the command fails unless `--yes` was passed — unattended destructive jobs therefore need both `--non-interactive` and `--yes`.

Confirming a Workflow approves its full sequence once and passes that approval to each command in the list. `--non-interactive` propagates to every entry and can only make inner commands stricter.

Only commands that ask for confirmation accept `--yes`.

## Human output and machine output

In normal terminal output, command results and reports go to stdout while errors and progress go to stderr.

For commands that support `--json`, stdout receives a single JSON document (on success or failure) once argument parsing succeeds, with progress on stderr or suppressed and no interactive prompts (missing confirmation becomes a JSON failure). Argument parsing errors and `--help` occur before JSON mode and print normal CLI text.

Each command's reference page notes whether it supports `--json` (or always outputs structured data), and [JSON output](ai-agents.md#json-output) lists the fields.

## Dry runs

`--dry-run` on `initialise`, `build`, `load`, `test`, `wipe`, `unbind`, `mirror` and `catalogue-dashboard` reads what the command needs, settles its plan and changes nothing. Every one prints its plan in the same frame. In this Build dry run, nothing in the project declares the reject and staging tables an earlier load left in each item, nor the delete-key table it left in the Warehouse, so Build would prune them:

<!-- cli-capture: {"id": "201-build-prune-dry-run", "title": "Build dry run · prune what the project does not declare"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build dry run · prune what the project does not declare">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing
  Warehouse/Operations
  Warehouse/Reporting


Build

  Check target occupancy                                                                                   0.0s
  Resolve semantic data sources                                                                            0.0s
  Read catalogue                                                                                           2.2s
    Read Warehouse/Operations inventory                                                                    0.3s
    Read Warehouse/Reporting inventory                                                                     0.3s
    Read Warehouse/Catalogue inventory                                                                     0.0s
    Read Lakehouse/Landing inventory  (39.2s waiting for Spark)                                           48.5s
  Read target inventories                                                                                 49.2s
  Resolve physical shortcut targets                                                                        0.1s
  Read semantic sources                                                                                    0.0s
  Prepare bundle                                                                                           0.0s
<span class="terminal-status-green">✓ Build                                                                                                   54.0s</span>

Build plan (dry run) — Workspace Parcel Development

Lakehouse/Landing → Landing
  Prune
    1 table, the last load&#x27;s rejects
      Parcel.LiveStatus_Reject
    1 table, the last load&#x27;s staging
      Parcel.LiveStatus_Staging

Warehouse/Operations → Operations
  Prune
    1 table, data lost
      Parcel.LiveStatus_Delete
    1 table, the last load&#x27;s rejects
      Parcel.LiveStatus_Reject
    1 table, the last load&#x27;s staging
      Parcel.LiveStatus_Staging

Totals
  Prune      5

24 objects left out (unchanged or not selected).

Run weaver build without --dry-run to apply this plan.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

- The heading names the command and workspace.
- Each item is shown as its logical name → its physical Fabric item.
- Under each item, changes are grouped by what the command does to them. Each group starts with a count per kind of object, with any detail that changes what it means, then lists at most 10 names and "and N more".
- Weaver's own objects in the `_` schema are not listed; `--json` carries them. A Build that changes only those objects says `No changes to the project's objects.`, and one that changes nothing says `No changes.`
- Warnings a reader must see first come next, then the totals, notes such as what the selection left out, and the command that applies the plan. A total of zero is not printed.
- Every dry run ends `Nothing was changed.` and `--json gives every action.`

The groups always appear in this order:

| Group | Meaning |
| --- | --- |
| Drop, data lost | Removed or emptied, with its rows or files. A Build that recreates a Table or Folder says so; the next Load refills it. |
| Drop, definition only | Removed with no data lost: a View, procedure, file, schema or rows in the catalogue, or a Shortcut whose source data is kept. |
| Drop, run state | Recorded run state removed from the catalogue, such as load progress and statuses during Unbind, without dropping physical data. |
| Prune | Found in a target but declared by nothing in the project, so Build removes it. The detail says what goes with it: its data, a load's sibling rejects or staging, only its definition, or only a Shortcut whose source data is kept. |
| Create | Added. |
| Update | A definition replaced or refreshed while its content is kept. Where a semantic model is redeployed, the group says Power BI may clear model data until the next refresh. |
| Load | Loaded by `weaver load`, with the loads each object waits for. |
| Refresh | A semantic model whose data Power BI reloads. |
| Run | A Test or Assumption `weaver test` runs. |
| Materialise (source kept) | A borrowed object copied into the destination; the source is kept. |
| Borrow from the source | Read from a mirror's source in place, through Shortcuts or Views. |
| Keep | Left as it is, such as the item and its data when it is unbound and no longer declared. |

A `Prohibit rebuild` object a Build would otherwise rebuild is under **Keep**, with the detail `Prohibit rebuild`. One that a removal reaches stays in its **Drop** group, listed first and marked with the reason, as in `Name (Prohibit rebuild; --rebuild)`. A listed name can carry its reason in parentheses, such as `Parcel.StatusEvent (changed)` or `Parcel.CurrentStatus (impact from Parcel.StatusEvent)`.

`wipe`, `unbind` and `mirror` show the same plan before they ask for confirmation, without "(dry run)" in the heading and without the two closing lines. `--json` writes each command's full document instead of this text; see [JSON output](ai-agents.md#json-output). In Python, each dry-run result's `summary()` returns this text; see [Python results](python/results.md).

## Status and exit semantics

Completed commands exit `0`; rejected requests, failed operations, unsuccessful reports, missing confirmations and argument errors exit non-zero.

Report-bearing commands set their exit code from the report itself: a Load or Test with failures exits non-zero even though the report printed cleanly, and Health exits `0` only when Green. Commands that submit asynchronous Fabric jobs report whether submission succeeded rather than waiting for the remote job unless documented otherwise.

Cancelling an interactive prompt before anything changes (such as declining a Workflow or cancelling `initialise`) exits without claiming work ran. Destructive commands document their exact cancellation exit codes on their own pages.

Inside a Workflow, Test and Health findings let remaining steps run and then cause the workflow to exit `1`, whereas execution errors stop the workflow immediately with earlier steps left in place. Inside an interactive Session, failed commands return to the prompt and the Session exits `0` on `exit`, `quit` or EOF.

## Interruption

At a Session prompt, `Ctrl-C` clears the current line and shows a fresh prompt. During a running Session command, `Ctrl-C` stops that command, reports `interrupted`, and keeps the Session open (pasted multiline input stops after the first interrupted or failed command). At a source edit-and-retry prompt, `Ctrl-C`, EOF and Escape decline the retry and keep the original failure.

Interrupting a standalone command stops the process without rolling back work already applied. For automation, use each operation's recovery and rerunnability rather than assuming an interrupt leaves a clean rollback or final JSON document.

## Defined behaviour

See [Workflow behaviour](operation-behaviour/workflow.md), [Session and runtime behaviour](operation-behaviour/session-runtime.md) and [Health behaviour](operation-behaviour/health.md) for operation-specific details.
