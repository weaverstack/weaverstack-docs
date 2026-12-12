# Develop using Mirror

Development sometimes needs an estate's existing data without a separate load of every unchanged object. Mirror establishes a baseline that borrows that data, using the same project files with a separate configuration for development targets. Objects you change become local through Build, while unchanged objects can continue to borrow from the source.

If you are new to Weaver, work through [The development cycle](../development-cycle.md) first. **Mirror empties and rebuilds the destination catalogue and every selected destination target** (including any previous local materialisations there), while leaving source items untouched. Use it when you want a fresh baseline, not on every edit.

## Prepare existing destinations in the same workspace

This first example keeps source and destination in one workspace; [mirror from another workspace](#mirror-from-another-workspace) covers a separate development workspace. It starts from the [connected Landing and Operations project](../connected-items/index.md) (`Catalogue`, `Operations` and `Landing`). Mirror requires existing destination Warehouses for the catalogue and Operations, which it empties before rebuilding them — it does not create Fabric items.

1. In the Fabric portal, create two Warehouses in `Parcel Development`: `CatalogueDev` and `OperationsDev`.
2. Add a separate configuration beside the project without modifying `workspace-development.yml`:

```yaml title="workspace-mirror.yml"
workspace: Parcel Development
catalogue: Warehouse/CatalogueDev
mirror: Warehouse/Catalogue

targets:
  Warehouse/Operations: OperationsDev
```

`mirror` names the source catalogue; `catalogue` and `targets` name the destinations. The source physical item (`Operations`) comes from the source catalogue's recorded binding rather than this file, and only items listed under `targets` are rebound to development copies.

Preview the mirror first. The dry run checks the source catalogue and shows what each destination loses, what it borrows from the source and what is kept, without changing anything:

```bash
weaver mirror --dry-run --workspace-config workspace-mirror.yml
```

In the Terminal, Weaver shows the same plan again and asks once before emptying the destinations. Compare the plan with the names above; answer `y` only if they match. Declining changes nothing. In a Notebook, review `weaver.mirror(..., dry_run=True).summary()` before running the mirror.

Run Mirror:

```bash
weaver mirror --workspace-config workspace-mirror.yml
```

<!-- cli-capture: {"id": "140-mirror", "title": "Mirror · fork the catalogue into development"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Mirror · fork the catalogue into development">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Mirror plan — Workspace Parcel Development

Warehouse/CatalogueDev (catalogue)
  Drop, data lost
    everything in it, emptied first, with its load and test history
  Create
    every item&#x27;s rows, copied from Warehouse/Catalogue, with their load progress, load and test status
  Keep
    Warehouse/Catalogue, only read; its load and test history is not copied

Warehouse/Operations → OperationsDev
  Drop, data lost
    everything in OperationsDev, emptied first
  Create
    its procedures and functions, copied from Operations
  Borrow from the source
    1 view, as views over Operations
    9 tables, as views over Operations
    9 shortcuts, to other items, recreated
  Keep
    Warehouse/Operations, which is only read

Empty these targets? This cannot be undone. [y/N] y

Mirror

  Planning the mirror                                                                                      5.0s
→   Wipe Warehouse/CatalogueDev · 1 action
→   Wipe Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Wipe Warehouse/OperationsDev · 1 action                                                                0.4s</span>
→   Reconstruct Warehouse/OperationsDev · 2 actions
→   Recreate views over other items in Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Wipe Warehouse/CatalogueDev · 1 action                                                                 0.7s</span>
→   Warehouse/CatalogueDev · Catalogue: creating schemas · 1 action
<span class="terminal-status-green">✓   Reconstruct Warehouse/OperationsDev · 2 actions                                                        0.3s</span>
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: creating schemas · 1 action                                        0.0s</span>
→   Warehouse/CatalogueDev · Catalogue: building objects · 24 actions
<span class="terminal-status-green">✓   Recreate views over other items in Warehouse/OperationsDev · 1 action                                  0.5s</span>
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: building objects · 24 actions                                      4.2s</span>
→   Warehouse/CatalogueDev · Catalogue: updating catalogue definitions · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: updating catalogue definitions · 1 action                          4.0s</span>
→   Warehouse/CatalogueDev · Catalogue: finalising catalogue · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: finalising catalogue · 1 action                                    0.6s</span>
→   Recreate catalogue views in Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Recreate catalogue views in Warehouse/OperationsDev · 1 action                                         0.1s</span>
→   Copy procedures and functions into Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Copy procedures and functions into Warehouse/OperationsDev · 1 action                                  0.4s</span>
→   Warehouse/CatalogueDev · Forking the catalogue and binding items · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Forking the catalogue and binding items · 1 action                           10.3s</span>
  Mirroring                                                                                               20.3s
<span class="terminal-status-green">✓ Mirror                                                                                                  26.6s</span>

Mirror complete
  Catalogue  Warehouse/Catalogue → Warehouse/CatalogueDev
  1 item mirrored
  2 destinations emptied
</code></pre>
</figure>
<!-- /cli-capture -->

Mirror emptied CatalogueDev and OperationsDev and rebuilt them from the source estate. Unchanged objects start as borrowed source data: OperationsDev presents Operations' Tables through local Views, and `_.Mirror` in CatalogueDev lists every borrowed object. The project's logical items and Weaver documents are unchanged.

Inspect the baseline:

```bash
weaver health --workspace-config workspace-mirror.yml
```

<!-- cli-capture: {"id": "141-mirror-health", "title": "Health · the mirrored development estate"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Health · the mirrored development estate">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Health

  Read catalogue                                                                                           5.6s
  Read the mirrored catalogue                                                                              2.8s
  Check installed items                                                                                    0.1s
  Read installed objects                                                                                   2.1s
<span class="terminal-status-green">✓ Health                                                                                                  10.6s</span>

<span class="terminal-status-amber">Weaver Health  Amber</span>

<span class="terminal-status-green">Load    Green</span>
  Last load activity   0h 0m ago
<span class="terminal-status-green">  15 succeeded</span>

<span class="terminal-status-amber">Tests   Amber</span>
<span class="terminal-status-green">  4 succeeded</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Parcel.CurrentStatusMatches</span>
<span class="terminal-status-green">          Warehouse/Operations/Parcel.StatusEvent has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Parcel.StatusIsKnown</span>
<span class="terminal-status-green">          Warehouse/Operations/Parcel.StatusEvent has been loaded since this validation passed</span>

<span class="terminal-status-green">Build   Green</span>
  Installed estate consistent (69 objects)

Slowest loads
  Warehouse/Operations/Parcel.RawEvents               3.6s
  Warehouse/Operations/Parcel.LiveStatus              3.6s
  Warehouse/Operations/Reference.Depot                3.6s
  Warehouse/Operations/Parcel.LakehouseCurrentStatus  3.1s
  Warehouse/Operations/Parcel.StatusEvent             2.1s

Largest changes
  Warehouse/Operations/Parcel.StatusEvent     read 3  +3 ~0 -0 !0
  Warehouse/Operations/Parcel.Daily           read 1  +1 ~0 -1 !0
  Warehouse/Operations/Parcel.Events          read 1  +1 ~0 -1 !0
  Warehouse/Operations/Parcel.RawEvents       read 1  +1 ~0 -1 !0
  Warehouse/Operations/Parcel.Summary         read 1  +1 ~0 -1 !0
</code></pre>
</figure>
<!-- /cli-capture -->

Health reads borrowed objects' Load state from the source catalogue, so the mirrored estate starts with the source's history and findings.

See [Borrowed and local data](borrowed-and-local-data.md) for borrowed and local data. Exact Mirror selection, authorisation and failure boundaries are in [Mirror operation behaviour](../../reference/operation-behaviour/mirror.md).

## Change only the work that needs to become local

After a successful Mirror, the same project source and [development cycle](../development-cycle.md#edit-and-iterate) apply. The difference is the destination: Build, Load, Test and Health use `--workspace-config workspace-mirror.yml` to operate the mirrored estate.

Correct an earlier event's depot in the required `Warehouse/Operations/Parcel.StatusEvent.sql`. Replace this row:

```sql
    ('P-1001', 1, 'Accepted', 'North'),
```

with:

```sql
    ('P-1001', 1, 'Accepted', 'East'),
```

This changes event history without changing P-1001's latest status. Check, preview and install it against the mirrored destinations:

```bash
weaver check
weaver build --item Warehouse/Operations --dry-run --workspace-config workspace-mirror.yml
weaver build --item Warehouse/Operations --workspace-config workspace-mirror.yml
weaver load Warehouse/Operations --stale --workspace-config workspace-mirror.yml
weaver test Warehouse/Operations --workspace-config workspace-mirror.yml
```

Review the preview before applying Build. In Fabric, query `Parcel.StatusEvent` in **OperationsDev** and **Operations**. P-1001's sequence 1 should now read `Accepted / East` in development and still `Accepted / North` at the source. Sequence 2 remains `In transit / Central` in both, so the generated current-status Test and known-status Assumption should still pass.

Look at `Parcel.LakehouseCurrentStatus` too: it stays borrowed as a View in `OperationsDev` over the unchanged source data, so you fixed one branch without copying or reloading that Table.

Build compares your project against the copied catalogue declarations: the edited `StatusEvent` and its affected `CurrentStatus` View become local, while unchanged objects stay borrowed. For each object made local, its `_.Mirror` row is marked deleted (retained as history). Items outside the Build selection stay untouched; Load runs your local objects while borrowed data stays owned and loaded at its source.

Borrowed Warehouse Tables and Views appear as local Views; borrowed Lakehouse Tables and Folders use shortcuts (with local wrapper Views for source Views). Health reads borrowed Load state from the source catalogue and local state from development.

When a kept borrowed Table or Folder (`Prohibit rebuild: true` or `--no-rebuild`) changes or is affected, Build preserves its contents by copying from the source — Warehouse CTAS (with its primary key restored by `_.[Reconcile keys]`), full Lakehouse Delta table copy, or recursive Folder copy — keeping its bookmark intact. Lakehouse table copies own their own files with history starting at the copy. Note that Folder copies are not atomic snapshots while the source changes, and `Prohibit rebuild` applies only to Build (unless overridden with `--rebuild`), not Wipe or re-mirroring (see [Protecting data](../../lakehouse/protecting-data.md)).

## Mirror from another workspace

A separate development workspace can borrow production Lakehouse data directly. Mirror reads a source catalogue in another workspace and borrows its Lakehouses across the boundary. A Warehouse borrows through Views, which read only their own workspace, so the Warehouse is built in development instead.

Suppose `Parcel Production` holds the estate from [workspace mappings](../environments/index.md#keep-development-and-production-bindings-separate): the `ParcelCatalogue` catalogue, the `ParcelLanding` Lakehouse and the `ParcelOperations` Warehouse. In a separate workspace, `Parcel Sandbox`, create three empty items with the same names: Warehouses `ParcelCatalogue` and `ParcelOperations`, and Lakehouse `ParcelLanding`. Then describe the sandbox beside the project:

```yaml title="workspace-sandbox.yml"
workspace: Parcel Sandbox
catalogue: Warehouse/ParcelCatalogue
environment: Parcel Development/Weaver
mirror: Parcel Production/Warehouse/ParcelCatalogue

targets:
  Lakehouse/Landing: ParcelLanding
  Warehouse/Operations: ParcelOperations
```

`mirror` names the source catalogue with its workspace. `catalogue` and `targets` are always in `workspace`. Mirror binds each source item by its Fabric IDs, so the sandbox can reuse production's names. Mirroring a Lakehouse runs Spark work, so `environment` names a published Weaver Environment; this one reuses the Environment in `Parcel Development`.

Mirror, and later Load, Test and Health, read `Parcel Production`. The identity running them needs read access to the production catalogue and `ParcelLanding`; see [Permissions](../../reference/permissions.md).

Mirror only the Lakehouse:

```bash
weaver mirror --item Lakehouse/Landing --workspace-config workspace-sandbox.yml
```

Without `--item`, Mirror selects every configured target, and `Warehouse/Operations` is refused before anything is emptied. Mirror asks once before emptying the sandbox's `ParcelCatalogue` and `ParcelLanding`.

The sandbox's `ParcelLanding` now presents production's Tables and Folders through shortcuts into `Parcel Production`, with local wrapper Views over its Views. Mirror read production's catalogue rows over T-SQL and wrote them into the sandbox's `ParcelCatalogue`. The sandbox catalogue claims only items in `Parcel Sandbox`: `Warehouse/Operations`, left in production, is not claimed.

Build and load the Warehouse in the sandbox:

```bash
weaver build --item Warehouse/Operations --workspace-config workspace-sandbox.yml
weaver load Warehouse/Operations --workspace-config workspace-sandbox.yml
weaver health --workspace-config workspace-sandbox.yml
```

Build installs Operations into the sandbox's `ParcelOperations` as a new item. Its logical Shortcut to `Lakehouse/Landing` resolves to the sandbox's `ParcelLanding`, so Operations reads production's Landing data through the borrowed Tables. Load runs Operations' work in the sandbox; Landing stays borrowed and is loaded in production. Health reads the borrowed Landing objects' state from `ParcelCatalogue` in `Parcel Production`. Nothing in `Parcel Production` changes.

The shared Environment needs Read permission, and both workspaces must have the same capacity and network security settings. The sandbox supplies its own pool and compute settings; see [Running Python in Fabric](../../lakehouse/runtime.md#use-a-shared-environment).

From here the development cycle is the one above: a changed Landing object becomes local in the sandbox when Build selects it.

## Reset only when a new source baseline is intended

Run Mirror again only when you want to replace the destination catalogue and every selected target with a fresh baseline — any local materialisations inside those targets are wiped. Preflight failures leave destinations untouched, but a failure once execution starts does not restore the previous catalogue or targets.

Selective mirroring still rebuilds the destination catalogue while rebinding only the items you select. Within one workspace, unselected installations stay pointed at the source targets; across workspaces, unselected remote items are left unclaimed for Build to install. A catalogue-only Mirror copies installed and current state without emptying item targets, and starts `_.Log` and `_.LoadStatistic` empty in the destination. Rebinding from an already-mirrored source is refused rather than chaining mirrors.

See [Mirror and materialisation strategies](strategies.md) for these narrower setups, [Mirror behaviour](../../reference/operation-behaviour/mirror.md) for the exact selection and failure rules, and [The development cycle](../development-cycle.md) for day-to-day iteration once your baseline is set up.
