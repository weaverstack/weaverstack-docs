# `weaver mirror`

<!-- BEGIN GENERATED CLI -->

## Synopsis

```text
weaver mirror [-h] [--item ITEM[=TARGET]] [--no-item] [--mirror CATALOGUE] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] [--environment ENVIRONMENT] [--catalogue CATALOGUE] [--dry-run] [--yes] [--json] [--non-interactive]
```

## Options

`-h, --help`
: show this help message and exit

`--item ITEM[=TARGET]`
: A logical item to rebind, such as Warehouse/Model or Warehouse/Model=Warehouse/Model_Dev. Repeat to select multiple items. Naming none selects every configured target.

`--no-item`
: Fork the catalogue and rebind no physical item.

`--mirror CATALOGUE`
: Catalogue to fork, for example Warehouse/Weaver. Overrides mirror: in workspace configuration.

`--workspace WORKSPACE`
: Fabric Workspace name.

`--workspace-config WORKSPACE_CONFIG`
: Workspace configuration file.

`--environment ENVIRONMENT`
: Fabric Environment name or Workspace/Environment reference.

`--catalogue CATALOGUE`
: Where the Weaver catalogue lives, for example Warehouse/Weaver.

`--dry-run`
: Check the source and show what each destination loses and gains.

`--yes`
: Authorise emptying the destinations without asking.

`--json`
: Emit the result as JSON.

`--non-interactive`
: Do not read stdin, wait for a keypress or open browser sign-in. Missing authorisation or required input is an error.

<!-- END GENERATED CLI -->

## Responsibility and selection

`mirror` forks the catalogue selected by `--mirror` into the destination catalogue selected by `--catalogue`. Either value may instead come from workspace configuration. The source may be in another workspace, written `Workspace/Warehouse/Name`; the destination is always in the command's workspace.

`--item ITEM` selects a logical Weaver item and uses its configured destination target. `ITEM=TARGET` supplies or overrides that physical destination binding. Repeat the option to select several items. Omitting `--item` selects every configured target; use `--no-item` to fork only the catalogue. `--item` and `--no-item` cannot be combined. From a source in another workspace, only Lakehouse items can be selected; a selected Warehouse installed there is refused before anything is emptied. See [Mirror behaviour](../operation-behaviour/mirror.md#item-selection).

## Execution

Mirroring is destructive at the destination. Weaver resolves the source and destination together, proves that it can read the source catalogue, settles the item mappings and determines every destination that will be emptied before asking for confirmation. Execution uses that same settled plan.

The destination catalogue is emptied and rebuilt from the source catalogue. Selected destination items are also emptied and reconstructed from their source bindings. The source catalogue is read before any destination is changed.

`--dry-run` stops after checking the source and prints the plan without emptying anything. It reads only what checking reads, and needs no `--yes` and no Spark. In human output, the settled plan is always displayed before confirmation; declining the prompt or withholding `--yes` when no prompt is available leaves the destinations unchanged.

Here the workspace configuration names a source catalogue in another workspace, and `--item Lakehouse/Landing` selects one Lakehouse. The destination catalogue and Lakehouse are emptied, the catalogue receives the source's rows, and the Lakehouse borrows the source's Tables and Folders through Shortcuts:

<!-- cli-capture: {"id": "207-mirror-dry-run", "title": "Mirror dry run · one Lakehouse from another workspace"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Mirror dry run · one Lakehouse from another workspace">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Mirror plan (dry run) — Workspace Parcel Development

Warehouse/Catalogue (catalogue)
  Drop, data lost
    everything in it, emptied first, with its load and test history
  Create
    every item&#x27;s rows, copied from Parcel Production/Warehouse/Catalogue, with their load progress, load and test status
  Keep
    Parcel Production/Warehouse/Catalogue, only read; its load and test history is not copied

Lakehouse/Landing → Landing
  Drop, data lost
    everything in Landing, emptied first
  Borrow from the source
    107 folders, as shortcuts to Landing
    209 tables, as shortcuts to Landing
    6 shortcuts, to other items, recreated
  Keep
    Lakehouse/Landing in workspace Parcel Production, which is only read

Run weaver mirror without --dry-run to mirror; --yes skips the confirmation.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

The plan is in the [shared dry-run frame](../cli.md#dry-runs).

## Interaction

Without `--yes`, an interactive invocation asks once after displaying the settled plan, the dry-run frame without its closing lines. `--yes` authorises every destination named by that plan but does not hide the preview.

`--non-interactive` prevents prompts and browser sign-in; it does not approve emptying. Unattended execution requires `--non-interactive --yes`. JSON mode never prompts and requires `--yes` unless `--dry-run` is used.

## Output and exit behaviour

Human output first shows the settled plan: what each destination loses, what it borrows from the source, and what is kept. Completion output reports the catalogue fork, the number of logical items mirrored and the number of physical destinations emptied.

`--json --dry-run` writes one plan document. `--json --yes` writes one result document. Without `--yes`, JSON mode writes one failure document and performs no mutation. Treat these documents as command output, not as a versioned schema guarantee.

The command exits `0` after a dry run or a completed mirror. Missing or declined confirmation exits `1`. Source validation happens before confirmation, so an unreadable or incompatible source fails without emptying a destination. Other planning, authentication and Fabric failures also produce a non-zero status.

## Examples

Preview the settled plan without changing anything:

```bash
weaver mirror \
  --workspace-config workspace-development.yml \
  --item Warehouse/Operations=Warehouse/ParcelOperations_Dev \
  --dry-run
```

Run it, reviewing the same plan at the confirmation prompt:

```bash
weaver mirror \
  --workspace-config workspace-development.yml \
  --item Warehouse/Operations=Warehouse/ParcelOperations_Dev
```

Mirror one Lakehouse from a catalogue in another workspace:

```bash
weaver mirror \
  --workspace "Parcel Sandbox" \
  --environment "Parcel Development/Weaver" \
  --mirror "Parcel Production/Warehouse/ParcelCatalogue" \
  --catalogue Warehouse/ParcelCatalogue \
  --item Lakehouse/Landing=Lakehouse/ParcelLanding
```

Mirroring a Lakehouse runs Spark work in Fabric, so name a published Weaver Environment. The identity running the command needs read access to the source catalogue and item; see [Permissions](../permissions.md).

Fork only the catalogue in unattended execution:

```bash
weaver mirror \
  --workspace "Parcel Development" \
  --mirror Warehouse/ParcelCatalogue \
  --catalogue Warehouse/ParcelCatalogue_Dev \
  --no-item \
  --non-interactive \
  --yes
```
