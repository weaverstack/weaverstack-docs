# How incremental Build selection works

When you edit one Weaver document, Build often selects a handful of objects and leaves the rest untouched. It decides what to rebuild by asking three questions within the items you selected:

1. Does the declaration still match what is certified in the catalogue?
2. Does the physical target still have that certified object in the expected form?
3. Which selected downstream objects depend on something that needs to be rebuilt?

Dependencies never widen the write scope into items you did not select.

## Certification is the starting point

A successful Build records each installed object, its physical kind and its signature in `_.Registry`. A physical Table or View with a matching name is only treated as Weaver-owned if it has matching certification in the catalogue.

Signatures capture the installable definition — your code, queries, relevant metadata, dependencies and generated code — rather than file timestamps or git history. The hash format itself is internal. Two rules matter when you edit files:

- **Python `lib/` helpers:** a Python document signs only its own file, and each helper signs its own bytes. Editing, adding or removing a `lib/` helper marks every installed object that imports it (directly or through other helpers) as impacted (`helper impacts` in the install selection).
- **`Cluster by`:** clustering changes no rows or query results, so `Cluster by` is outside signatures. Changing only `Cluster by` writes `_.KeyDictionary` without rebuilding the Table, setting it to load or impacting its readers; the Table's next Load applies the clustering.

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

## Override selection for one Build

By default, any definition change rebuilds the object and impacts every installed descendant in the selected items: descendants are rebuilt, except that `Prohibit rebuild` Tables and Folders keep their data and are set to load, and Shortcuts are refreshed in place. That is the safest rule, because Weaver never tries to guess whether an edit changed data or only metadata or performance.

When you know a specific change does not need a full reset—or when you intentionally want to reset a protected Table—three directives answer two separate questions for a single Build:

1. **What happens to the object itself: is its data reset?**
   - **`--rebuild NAME`** resets matched objects even when unchanged or marked `Prohibit rebuild` (prompting before dropping a protected Table or Folder; pass `--yes` unattended).
   - **`--no-rebuild NAME`** keeps the object's rows or files, Delta history and Bookmark while updating its procedures, modules, validations, metadata and Registry row in place, and sets it to load. Incompatible declared changes (such as a Table redeclared as a View, a changed primary key, column/type/order mismatch, or switching `Track changes` off) are refused before anything changes.
2. **Does the object's change go further: are its readers impacted?**
   - **`--no-impact NAME`** stops a changed or rebuilt object's change from propagating to its readers and preserves its Registry build date. It is ignored if an ancestor's change reaches the object. Keep a `no_impact` flag or file in force until a Build with it succeeds.

Common deployment scenarios:

| Situation | Directives | Result |
| --- | --- | --- |
| Edit a description, note or query optimisation that produces the same data | `--no-rebuild X --no-impact X` | Keeps `X`'s data and bookmark, updates its code and metadata in place, sets `X` to load, and leaves readers untouched. |
| Switch `Track changes: true` on for an existing Table without losing rows | `--no-rebuild X` | Keeps `X`'s rows and bookmark, switches its load code and key dictionary in place; the next Load applies the tracked key and clustering. |
| Reset a `Prohibit rebuild` Table on purpose | `--rebuild X` | Prompts for confirmation (or pass `--yes`), drops and recreates `X` empty, and rebuilds its readers. |
| Reformat or comment a shared Python `lib/` helper without triggering downstream rebuilds | `--no-impact lib/dates.py` | Redeploys the helper while leaving its importing Tables and Folders untouched. |
| Test overrides in dev and apply the exact same Build in production | `--build-selection build-selection.yml` | Commits YAML `rebuild`, `no_rebuild` and `no_impact` lists so dev and prod run identical overrides (also frozen into the bundle under `--bundle-only`). |

```yaml title="build-selection.yml"
no_rebuild:
  - Parcel.StatusEvent
no_impact:
  - Parcel.StatusEvent
```

```bash
weaver build --item Warehouse/Operations --build-selection build-selection.yml --dry-run
```

In a mirrored development workspace, Build follows the same rule as production: objects whose data is kept (`Prohibit rebuild` or `--no-rebuild`) are copied in from the source, while rebuilt objects are created empty without copying.

Entries are case-insensitive whole-name regular expressions: ordinary names like `Parcel.StatusEvent` and `lib/dates.py` work directly, and regex patterns such as `Parcel\..*` match groups of objects. Use full identities (`Lakehouse/Landing/Tables/Parcel.Event`) when a short name is ambiguous. See [Build selection file](../../reference/configuration-files/build-selection.md) for the YAML format and validation rules.

## Rebuild starts a new current state

Rebuilding a Table or Folder normally resets its bookmark and current Load state. Kept Tables and Folders (`Prohibit rebuild: true` or `--no-rebuild`) preserve their rows or files, Delta history and bookmark while still becoming Pending so the next Load runs their updated code. Rebuilding a Test or Assumption resets its current Test state. Impacted descendants get the same reset when rebuilt.

Objects Build skips keep their existing state, and operational history in `_.Log` and `_.LoadStatistic` is never cleared by a rebuild. Executed Build install summaries also count `pruned` objects alongside selected work so an item that only prunes undeclared objects is not reported as up to date.

See [Build behaviour](../../reference/operation-behaviour/build.md) for exact selection, removal, certification and failure rules, [Dependencies](../connected-items/dependencies.md) for the managed graph, and [Borrowed and local data](../mirror/borrowed-and-local-data.md) for mirrored state.
