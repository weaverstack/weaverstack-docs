# Protecting data

By default, Weaver assumes it can drop and recreate any Table or Folder it manages when its definition changes, then refill it on the next Load. That works for derived tables, but not for data that was expensive to collect or cannot be fetched again — an API history the provider no longer serves, a hand-supplied workbook, or an archive owned by another team. Acquired source files usually land in a Lakehouse, though the same rules apply to Warehouse Tables.

Before putting data under Weaver management, decide whether you can rebuild it from scratch. If you cannot, leave it in an external item and expose it through a physical Shortcut. If Weaver should manage the object's loads and metadata but Build must not drop and recreate it, add `Prohibit rebuild: true`.

## Choose the ownership boundary

Pick the option that matches how replaceable the data is:

| Situation | Pattern |
| --- | --- |
| Manually supplied Excel dump | External data + physical Shortcut |
| One-time historical source archive | External data + physical Shortcut |
| Another team owns the source | Physical Shortcut |
| Weaver Table accumulated through costly API calls | `Prohibit rebuild: true` |
| Weaver-managed Folder containing unrecoverable API responses | `Prohibit rebuild: true` |
| Ordinary reproducible derived Table | Normal Weaver management |

With a Shortcut, the underlying data stays outside Weaver's control. With `Prohibit rebuild`, Weaver still owns the object, but Build will not drop and recreate it when its definition changes.

## Keep irreplaceable sources outside Weaver ownership

Use a physical Shortcut for anything you cannot regenerate automatically:

- manually supplied Excel workbooks;
- one-off historical extracts;
- files supplied by another organisation;
- manually curated reference data;
- external archives; and
- any source without repeatable extraction.

Weaver manages the Shortcut pointer itself — creating, updating or removing it as your declaration changes — while leaving the underlying source untouched. Build and Load never treat the target of a physical Shortcut as a Weaver-owned Table or Folder.

For example, a Lakehouse physical Folder Shortcut can expose an archive held in another workspace without bringing that archive under Weaver management. See [Connect data with Shortcuts](shortcuts.md) for how to declare one, and the [Shortcut reference](../reference/weaver-documents/shortcut.md) for the supported physical target forms and workspace rules.

## Retain an existing Weaver-owned object

Add `Prohibit rebuild: true` to a Table or Folder header when Weaver should own the object, but Build must not drop and recreate the existing physical object on a definition change. A View holds no data to keep, so Build always replaces it from its definition:

```yaml
Prohibit rebuild: true
```

This fits Weaver-owned objects such as:

- costly API history accumulated over many Loads;
- API history the provider no longer serves;
- a Folder holding retained external responses;
- an object that is expensive to reconstruct;
- history built from an upstream that only exposes current state; or
- data whose reconstruction would hit rate limits or operational caps.

When Build plans a change that would normally recreate a protected object, it keeps the existing physical object, its rows or files, Delta history and Bookmark in place, updates its procedures, modules, validations, metadata and Registry row, and sets it to load. Its descendants are still impacted unless you pass `--no-impact`.

If your edit changes the Table's declared columns, order, types, primary key, `Not null` list, `Identity`, or switches `Track changes` off, Build refuses the change before modifying anything so the existing data is left intact. A kept Table without a `Schema` declaration has no declared columns to compare, so a column change there surfaces at its next Load. Switching `Track changes` **on** for a protected Table is applied in place without rewriting rows. For a one-off edit to an unprotected Table or Folder that does not require resetting its data, pass `--no-rebuild NAME` on that Build instead of adding `Prohibit rebuild: true` permanently. See [Build behaviour](../reference/operation-behaviour/build.md) for the complete decision and refusal rules, and [Common metadata](../reference/weaver-documents/common-metadata.md) for the field syntax and default.

## A kept borrowed object can become local without resetting its contents

In a Mirror, when Build materialises a changed or affected kept Table or Folder (`Prohibit rebuild: true` or `--no-rebuild`), it preserves the borrowed data instead of dropping the shortcut and starting empty. Warehouse Tables copy rows with native CTAS after removing the destination wrapper View and restore the source primary key via `_.[Reconcile keys]`; Lakehouse Delta Tables copy in full after removing the shortcut so the copy owns its own data files; Folders use recursive copy. The bookmark is preserved as well. Unprotected objects in a Mirror are dropped and recreated empty instead.

Check the Build preview before running, because removing the destination shortcut or view is still a change to the destination item. The source stays untouched, but if the copy fails partway through there is no automatic rollback and the destination can be left incomplete. A Lakehouse table copy starts its Delta history at the copy, and a Folder copy is not an atomic snapshot if the source is changing at the same time. If you need a clean backup or snapshot, copy or migrate the data separately.

## What `Prohibit rebuild` does not cover { #know-what-prohibit-rebuild-does-not-do }

**Warning:** `Prohibit rebuild` only stops ordinary Build changes from dropping and recreating an existing object. `--rebuild`, Load, reload, Wipe and Mirror do not treat it as a general retention lock.

Specifically:

- `weaver build --rebuild NAME` resets a protected Table or Folder on purpose (asking for confirmation first, or `--yes` unattended).
- A normal Load still inserts, updates or deletes rows according to the Table or Folder logic.
- `weaver load --reload` empties each selected Table and rebuilds it from the initial bookmark.
- Wipe removes managed contents within the confirmed scope.
- Re-mirroring empties and rebuilds the selected destination catalogue and targets.
- First-time Build still creates the object when nothing exists yet.
- The object remains Weaver-owned.
- External data behind a physical Shortcut is already outside Weaver's ownership, so the flag has no effect there.

Non-destructive metadata or load-logic changes still install while the physical object stays untouched. If you actually need to change the physical structure, back up or migrate the data first before removing `Prohibit rebuild` or dropping the object.

## Revisit the choice when recovery changes

Recoverability changes over time: an upstream feed might stop keeping history, a manual archive might get a proper extraction job, or an API might tighten its rate limits. When that happens, revisit the same two questions — whether Weaver should own the data at all, and whether Build can recreate it without losing anything you can't get back — and switch between a physical Shortcut, `Prohibit rebuild: true`, and normal ownership accordingly.
