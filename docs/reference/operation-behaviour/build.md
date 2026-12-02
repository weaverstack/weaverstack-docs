# Build behaviour

Build takes a snapshot of project source, resolves destination bindings and prepares a canonical deployment plan. Normal execution installs it; `--dry-run` only presents it; `--bundle-only` retains executable input without installing.

## Inputs and selection

`SOURCE` defaults to the current directory on a desktop and Notebook Resources inside a Fabric session. An `abfss` source is accepted inside Fabric. The complete source is copied to a temporary snapshot before parsing; later source edits cannot change that invocation. The snapshot is removed after success or failure.

Repeatable `--item ITEM[=TARGET]` selects logical items and may override physical bindings. Naming none selects configured targets; an empty selection fails. Type selectors and `PowerBI/<project>` expand against project and configuration settings according to [Shared selection](shared-selection-and-identity.md). Parsing checks the complete project, while selected items define what Build reconciles; dependencies do not add an unselected item.

Lakehouse or Warehouse sources and Power BI definitions require separate Build calls. Build sources first when a model needs their installed metadata; a Workflow can sequence both calls. Reports have Build definitions, and no Load or Test steps.

## Source-item reconciliation

Before installation, Build validates source identities, metadata, dependency cycles, selection and bindings, resolves required targets, reads catalogue and physical state, and plans changes. Desktop preflight uses the Fabric inventory before starting Spark. Source items require a catalogue, and their targets must already exist; ordinary Build can create missing selected Power BI items, whereas Lakehouse and Warehouse targets are never created by Build.

Planning classifies new or changed source, affected selected descendants, protected work and managed declarations removed from source. Producers precede consumers and removal respects dependency order. Cross-item impact reaches a consumer only when both items are selected. Signatures are equality tokens, not a public digest algorithm. Physical presence and form also matter: matching source does not certify a missing object or adopt an uncertified object solely by name.

Build manages reconciliation inside each selected physical source item, including pruning undeclared Tables, Views, Schemas, Lakehouse Folders and Warehouse stored procedures.

A stored procedure in a selected Warehouse is kept when the project generates or declares it (generated Load, Test and Assumption procedures and authored [Warehouse programmables](../weaver-documents/warehouse-programmable.md)) or when a `_.Registry` row claims it. Weaver's fixed `_.Load` and `_.Test` are always kept. Build drops every other procedure in the Warehouse's inventory, including a hand-written procedure in `_` or in an item schema that no document declares. A procedure that is claimed but no longer declared is dropped once, through its claim. Engine schemas such as `dbo` and `sys` are not inventoried, so procedures there are left alone. The catalogue item prunes no procedures, because its Warehouse can hold another item's `_` schema. Procedure drops precede procedure installation and any schema prune, and preview lists them as destructive drops.

Keep externally owned or irreplaceable data in a separate physical item reached through a physical Shortcut. Unselected items are left untouched.

`Prohibit rebuild` retains existing protected data against ordinary replacement; it does not prevent first installation, deliberate Wipe or reload. In a mirrored development destination, edited protected borrowed objects can materialise locally: Warehouse CTAS retains source rows, Lakehouse Folders copy files and Delta Tables use shallow clone after shortcut removal and path release. Source data remains unchanged, retained bookmarks stay in place, changed Load definitions become Pending and failed materialisation blocks certification. Shallow clones initially depend on source data files and retention rather than forming a deep backup. Unprotected mirror replacement keeps ordinary reset behaviour.

## Power BI deployment modes

Native models and Reports can deploy without a catalogue. Configured or explicit targets resolve physical destinations; ordinary Build can create selected missing items. Selected semantic models deploy and verify readback even if their source signatures are unchanged. Catalogue-free selections redeploy and verify without recording catalogue state.

With a catalogue, verified model metadata, readback results and item registrations are published. Required model properties, removals and invalid-measure checks gate certification. A selected model completes deployment and readback before its linked Reports. A catalogue-backed Report-only Build with unchanged source can skip work; a linked Report-only update requires a suitable certified installed model. Without a catalogue, include its linked model in the same selection. Unrelated authored `byConnection` metadata is not reverse mapped.

`--data-source` / Python `data_sources` overrides supported shared-expression mappings. `--bind-data-sources` asks to bind supported sources to existing connections after deployment. Neither creates credentials, and authored files are not rewritten. See [mode matrix and binding rules](../power-bi/requirements-and-compatibility.md).

## Read-only preview

```bash
weaver build . --item PowerBI/Parcel --dry-run --workspace-config workspace-dev.yml
```

Preview uses the same canonical plan construction and reads destination state. The text output, in the [shared dry-run frame](../cli.md#dry-runs), gives each item's physical changes by consequence: Tables and Folders recreated empty or removed are data lost; Views, procedures, files, schemas and Shortcuts removed are definition only; redeployed semantic models note that Power BI may clear model data until the next refresh; materialised mirror copies keep their source; and a `Prohibit rebuild` object is kept, or, when a removal reaches it, named in its drop group as `Name (Prohibit rebuild)`. Weaver's own `_` objects are not listed, and a plan that changes only those says `No changes to the project's objects.` It names `weaver load` as the next step only when Tables or Folders are recreated empty. `--json` reports selected objects, action classifications, destructive consequences, certification/runtime/validation changes and uncertainty. It performs no target mutation, missing-item provisioning, catalogue publication, endpoint refresh or retained bundle write. Suitable existing targets are required; a missing selected Power BI target is not created by preview.

`--dry-run` and `--bundle-only` are mutually exclusive. `--bundle-path` requires bundle-only mode. Neither preview nor bundle-only mode creates missing targets.

## Retained bundle and installation

`--bundle-only` freezes destination-specific targets, payloads and action dependencies and keeps the bundle on disk. It still validates source and reads current catalogue and inventory state. `--bundle-path` must be absent or an empty directory; otherwise the returned path is a temporary-directory bundle. Install validates a local directory or `.weaver.zip` input before dispatch. It does not reopen source, retarget or replan; generate a new bundle if destination, source or bindings change. See [Build bundle format](../build-bundle-format.md).

Installation schedules ready actions using success dependencies, settlement ordering, resource limits and physical exclusions. Presentation sequences and batches are not global serial barriers. `--concurrency N` / Python `concurrency=N` adds a total invocation cap without changing resource ceilings or dependency rules. Independent work may continue after a known failure; dependent certification is blocked. Uncertain mutation outcomes are treated as failures rather than replayed automatically.

Spark-backed execution also requires a compatible Weaver Build runtime before dispatch. Desktop execution probes the published Environment for exact client version, plan format, Delta writer and executor capabilities; notebook execution checks the active runtime. This requirement applies whether or not authored Python `read()` runs. Warehouse-only and standalone Power BI Builds do not start Spark. See [Session runtime qualification](session-runtime.md#fabric-environment-qualification).

## State, outcomes and reruns

Before physical replacement, applicable certification and current-state rows are withdrawn or reset. Ordinary replaced loadables reset their bookmark and current Load state; rebuilt validations become Pending. Removed declarations lose current state. Unchanged and unselected source objects keep state; Log and LoadStatistic history remain. Protected mirror materialisation keeps its bookmark as noted above. Resets completed before a later failure are not restored.

Physical and runtime work precedes successful publication. Item and dictionary publication and final certification depend on required work and readback, so partial physical objects can exist without certification. A direct Build retains its installation report outside the temporary bundle and reports its path and action counts. Reported actions are `succeeded`, `failed` or `skipped`; skipped or blocked prerequisites do not certify dependent work.

Pre-plan source, request, state and capability errors raise without an installation result. Captured installation failures return a failed Build result; CLI exits `1`. A succeeded preview, bundle-only or installation result exits `0`. Build has no operation-wide rollback. An unchanged rerun of settled source items plans no work, whereas selected semantic models, catalogue-free deployments and some Report cases still deploy. Rerunning normal Build snapshots source and replans against the state left after failure.

See [`weaver build`](../cli/build.md), [`weaver install`](../cli/install.md), [Catalogue schema](../catalogue-schema.md) and [outcome vocabulary](fault-and-outcome-vocabulary.md).
