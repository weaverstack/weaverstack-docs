# Mirror and materialisation strategies

Mirror can establish more than one kind of development estate. You choose where each logical item's installed binding points, and each installed object either still reads source-owned data or has become local.

## Choose the estate shape

A Mirror always rebuilds a destination catalogue from an installed source catalogue. The items you select then determine which copied installations Weaver rebinds to development targets.

| Strategy | Installation binding after Mirror | Data ownership |
| --- | --- | --- |
| Source-bound copied installation | The copied binding still names the source target. | Data and execution remain at the source target. |
| Borrowed development target | The logical item is rebound to a development target containing borrowed physical forms and local execution work. | Rows or files remain source-owned. |
| Local materialisation | A later Build replaces selected borrowed forms with authored local forms in the development target. | The materialised objects become development-owned and loadable there. |

Unselected logical items remain source-bound in the copied catalogue. Selected items use the destination bindings settled for the Mirror. A catalogue can therefore describe both kinds at once.

For a borrowed Warehouse item, source Tables and Views are exposed as local Views. For a borrowed Lakehouse item, stored Tables and Folders are exposed through OneLake shortcuts and source Views through local wrapper Views. Weaver installs the execution work needed in the development target, but borrowed data is not loadable there. `_.Mirror` records the source address and borrowed physical form for each object that remains borrowed.

## Start with a catalogue-only branch

A catalogue-only Mirror rebuilds the destination catalogue without emptying or rebinding an item target. Installed and current state is copied, while operational log and load-statistic history starts empty. The copied item bindings therefore continue to name source targets.

This suits developing only one part of an estate locally: you fork the catalogue first, then Build the chosen item against its configured development target. Other items retain their copied source bindings.

A catalogue-only branch can carry existing `_.Mirror` state because it does not add another borrowing hop. Rebinding items from an already mirrored source is refused: borrowed state records one source hop, not a chain of mirrors.

## Mirror only the items that need development targets

Selective mirroring rebinds the logical items you name. Within one workspace, unselected installations retain source bindings; installations left in another workspace are unclaimed by the destination catalogue. You avoid creating development copies of items you will not change.

Weaver settles all selected destination bindings before it changes anything. It recreates logical Shortcuts against those final bindings and processes selected producer items before selected consumers where recorded Shortcuts require it. A selected destination cannot overlap a source read by the same run or another selected destination.

The destination catalogue and targets are in the resolved Fabric workspace. The source catalogue may be in another workspace; from there only Lakehouse items can be selected, and an unselected item installed there is left unclaimed for a later Build to install in the destination. The [Mirror operation reference](../../reference/operation-behaviour/mirror.md) defines item selection, binding checks and destructive scope.

## Let Build create a mixed estate

Build compares your project source, the copied certification and destination inventory. An unchanged borrowed object keeps its borrowed form and its `_.Mirror` row. When a selected borrowed object changed, or is an affected selected descendant, Build replaces the borrowed form with the authored local form and, after the physical work succeeds, marks that object's mirror record deleted. The record stays as the history of the catalogue mirrored.

Materialisation happens per object rather than converting the entire mirrored estate at once:

```text
unchanged object               → borrowed source data
changed selected object        → local development data
affected selected descendant   → local development data
unselected same-workspace item → copied source binding
unselected remote item         → unclaimed in destination
```

The result is a mixed estate. Load runs the locally materialised objects, while borrowed objects keep taking their Load state from the source catalogue where their data lives. Health reads both the installation and mirror records to show the combined state.

## Retain protected borrowed contents

When a kept Table or Folder (`Prohibit rebuild: true` or `--no-rebuild`) changes or is affected by an upstream change, Build preserves its borrowed data instead of recreating it empty: Warehouse Tables copy via CTAS (with `_.[Reconcile keys]` restoring the source primary key), Lakehouse Delta Tables copy in full (`SHOW CREATE TABLE` + `INSERT INTO ... SELECT *`, owning their own data files), and Folders use recursive copy, keeping the existing bookmark intact. Incompatible declared shape or key changes are refused before work starts, while switching `Track changes` on is applied in place.

Review the Build preview before running: Weaver removes the destination wrapper view or shortcut before copying, and a failed copy can leave partial local state with no automatic rollback. A Lakehouse table copy starts a fresh Delta history at the copy, and Folder copy is not an atomic snapshot if the source is changing at the same time. The source itself is never emptied. See [Protecting data](../../lakehouse/protecting-data.md) for when to keep data outside Weaver ownership altogether.

## Re-mirroring resets the baseline { #treat-re-mirroring-as-a-reset }

Running Mirror again empties and rebuilds the destination catalogue and every selected destination target from the source estate, replacing any local materialisations inside those targets with a fresh copy.

Treat re-mirroring as a full reset rather than part of your edit loop, and review the destination scope before confirming. Preflight failures leave destinations untouched, but a failure once execution starts does not restore the previous catalogue or targets.

For day-to-day edits after mirroring, use [The development cycle](../development-cycle.md). See the [Mirror operation reference](../../reference/operation-behaviour/mirror.md) for the exact planning, confirmation and recovery rules.
