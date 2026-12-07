# How incremental Build selection works

When you edit one Weaver document, Build often selects a handful of objects and leaves the rest untouched. It decides what to rebuild by asking three questions within the items you selected:

1. Does the declaration still match what is certified in the catalogue?
2. Does the physical target still have that certified object in the expected form?
3. Which selected downstream objects depend on something that needs to be rebuilt?

Dependencies never widen the write scope into items you did not select.

## Certification is the starting point

A successful Build records each installed object, its physical kind and its signature in `_.Registry`. A physical Table or View with a matching name is only treated as Weaver-owned if it has matching certification in the catalogue.

Signatures capture the installable definition — your code, queries, relevant metadata, dependencies and generated code — rather than file timestamps or git history. The hash format itself is internal.

Build also checks the physical inventory of each selected target so it catches objects that were dropped or replaced outside Weaver, even when the signature in `_.Registry` still matches.

## How an object is classified

Within the selected items, each object falls into one of four buckets:

- **New** — not yet installed in the expected form; Build installs it fresh.
- **Unchanged** — certification matches your declaration and the physical object is present in the expected form; Build skips it.
- **Changed** — the declaration or generated code changed, or the physical object is missing or has the wrong type; Build rebuilds it.
- **Impacted** — its own file did not change, but it depends on a changed or stale upstream object inside the selection, so Build rebuilds it against the new upstream generation.

Uncertified physical objects are never silently adopted as unchanged, and a certified Table that has gone missing or been replaced with a View is reconciled rather than skipped.

For Lakehouse and Warehouse items, running Build a second time with no further edits plans no work at all. Semantic models work differently: every selected semantic model compiles and deploys on each Build even when unchanged. An unchanged catalogue-backed Report-only Build can skip work, whereas catalogue-free model and Report selections always redeploy and verify.

## Why descendants appear

Consider a dependency chain:

```text
Parcel.Event → Parcel.CurrentStatus → Parcel.DispatchSummary
```

If `Parcel.Event` changes, existing downstream objects in the same Build selection were built against the older generation, so Build marks them impacted and rebuilds them even though their own source files did not change.

Adding a brand-new producer does not automatically mark every existing object as impacted — Build only propagates along existing managed dependencies.

Because a Table declaration generates a physical Table, load routines and catalogue rows together, Build updates whichever installed pieces need to change rather than thinking only in terms of source files.

## The item boundary stops propagation

Suppose a producer lives in `Lakehouse/Tracking` and a consumer lives in `Warehouse/Dispatch`:

```text
Lakehouse/Tracking/Parcel.Event
              ↓ logical Shortcut
Warehouse/Dispatch/Parcel.CurrentStatus
```

Building only `Lakehouse/Tracking` updates the producer without touching `Warehouse/Dispatch`. The consumer stays on its previous installed generation until you build `Warehouse/Dispatch` too:

```bash
weaver build \
  --item Lakehouse/Tracking \
  --item Warehouse/Dispatch
```

When both items are selected, impact crosses the logical Shortcut to the consumer. The `--item` set always defines what Build is allowed to modify.

## Logical Shortcuts can reveal deferred staleness

If a producer was rebuilt in an earlier Build without its consumer item, the consumer behind a logical Shortcut is now stale. The next time you build the consumer's item, Weaver refreshes the Shortcut path and affected consumers even though their source files did not change.

Once those consumers are rebuilt against the newer producer, another identical Build skips them as unchanged.

## Mirrored objects become local only when selected work needs them

In a mirrored development workspace, unchanged borrowed objects stay borrowed. When Build selects a borrowed object as changed or impacted, installing it replaces the borrowed view or shortcut with a local object and marks its `_.Mirror` row deleted (keeping the row as history). Unrelated borrowed objects stay borrowed, and items you did not select are untouched.

## Rebuild starts a new current state

Rebuilding a Table or Folder normally resets its bookmark and current Load state. Protected borrowed Tables and Folders (`Prohibit rebuild: true`) preserve their contents and bookmark when materialised — check the Build preview to confirm which path applies. Rebuilding a Test or Assumption resets its current Test state. Impacted descendants get the same reset when rebuilt.

Objects Build skips keep their existing state, and operational history in `_.Log` and `_.LoadStatistic` is never cleared by a rebuild. An existing data object marked `Prohibit rebuild: true` is kept in place rather than dropped and recreated (new objects with the flag are still installed on their first Build).

See [Build behaviour](../../reference/operation-behaviour/build.md) for exact selection, removal, certification and failure rules, [Dependencies](../connected-items/dependencies.md) for the managed graph, and [Borrowed and local data](../mirror/borrowed-and-local-data.md) for mirrored state.
