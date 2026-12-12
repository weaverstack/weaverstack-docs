# Recover failed work

A failed run can leave some work complete and other work still pending. Build, Load, Test and workflows do not roll back completed work when a later step fails, so recovery starts from that remaining state rather than from the beginning of the failed run. The appropriate operation depends on what needs repair: installed definitions, data processing or validation. This guide explains those choices and how to verify the result.

Recovery uses the project and configuration of the failed run. The examples below use the Parcel estate and `workspace-development.yml`; the Warehouse-only project uses `workspace-config.yml` instead. Named examples use `Parcel.StatusEvent`, the Operations Table; Views have no Load of their own.

Start with Health. It shows source data, model refreshes and validations together:

```bash
weaver health --workspace-config workspace-development.yml
```

## Choose the recovery

| Intended result | Operation |
| --- | --- |
| Reconcile corrected project source | Check, then rerun Build |
| Run failed, pending or stale data work | Rerun Load, normally with `--stale` for non-Green work |
| Reconstruct a selected Table from empty | Named Load with `--reload` |
| Re-evaluate installed validations | Rerun Test |
| Replace development with a fresh source baseline | Re-mirror after reviewing the destination plan |
| Leave selected physical targets or the estate empty | Wipe after a dry run |

## Reconcile corrected source

After correcting source or a Fabric condition:

```bash
weaver check
weaver build --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

Build reads the project and installed estate again and reconciles its selection. It does not resume a failed Build. Completed physical actions from the earlier attempt may still be present, so inspect the new report and Health result.

## Rerun failed or stale Load work

After correcting the data, runtime or permission condition, preview and run non-Green loadable work:

```bash
weaver load \
  --stale \
  --dry-run \
  --workspace-config workspace-development.yml

weaver load \
  --stale \
  --workspace-config workspace-development.yml
```

This runs the definitions last installed by Build (run Build first if your fix changed project files). Green upstream objects stay untouched.

## Include related work deliberately

After correcting the cause, preview a seed and its downstream work:

```bash
weaver load Warehouse/Operations --name Parcel.StatusEvent --descendants --dry-run --workspace-config workspace-development.yml
```

Drop `--dry-run` once the selection looks right. `--name` takes the object's name; it is matched as a whole-name regular expression. Expansion stays within the named items and does not pull in unselected sibling prerequisites. See [Run part of an estate](../selective-runs/index.md) for examples in both directions.

## Reconstruct a Table

Reload **empties each reached selected Table and resets its bookmark/progress before loading it**. Use it only when reconstruction from empty is intended:

```bash
weaver load Warehouse/Operations --name Parcel.StatusEvent --reload --dry-run --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "130-reload-preview", "title": "Reload preview · one Table"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Reload preview · one Table">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load (dry run)

  Read catalogue                                                                                           3.0s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                                                          0.0s
  Plan the run                                                                                             0.0s
<span class="terminal-status-green">✓ Load (dry run)                                                                                           3.0s</span>

Load plan (dry run) — Workspace Parcel Development

Warehouse/Operations → Operations
  Drop, data lost
    1 table, emptied and reloaded from the start
      Parcel.StatusEvent

--reload empties every selected table and resets its load progress, so each loads again from the start of its source. The rows there now are lost.

Totals
  Drop, data lost      1

8 objects left out (not selected).

Run weaver load --reload without --dry-run to apply this plan.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

The preview names exactly the Tables that will be emptied. Then run it:

```bash
weaver load Warehouse/Operations --name Parcel.StatusEvent --reload --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "131-reload", "title": "Reload · reconstruct StatusEvent from empty"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Reload · reconstruct StatusEvent from empty">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.8s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                                                          0.0s
→   Load Warehouse/Operations/Parcel.StatusEvent
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.StatusEvent  (read 3, +3 ~0 -0 !0)                                    3.2s</span>
  Execute                                                                                                  3.9s
  Record what the run did                                                                                  1.0s
<span class="terminal-status-green">✓ Load                                                                                                     8.8s</span>

<span class="terminal-status-green">load (reload) succeeded: Warehouse/Operations</span>

Load summary
<span class="terminal-status-green">    1 succeeded</span>
    0 failed
  Rows
    read                   3
    inserted               3
    updated                0
    deleted                0
    rejected               0

  Workflow: a53ad0d83dfc4909acfd1f2cc98b3039
</code></pre>
</figure>
<!-- /cli-capture -->

The three events were inserted into an empty Table (`+3`), each with a new `Row insert datetime`, and the Table's bookmark restarted from that Load.

Plain named Reload runs only the matched Tables; adding `--ancestors` or `--descendants` widens both the selection and which Tables get emptied. Folders cannot be reloaded, and `--stale` cannot be combined with `--reload`. If a reload fails partway through after emptying a Table, the previous rows are not automatically restored.

## Continue partial work only when its output is usable

`--fault-tolerant` lets independent work continue and can publish valid rows/files alongside retained rejects, up to each object's reject threshold. It does not turn failures into success. By default a descendant runs after an upstream load fails and reads what that load last published; a Table or Folder that declares `Fault tolerance: block` keeps everything beneath it out of the run instead, and unresolved upstream work always does. Review node outcomes before using partial output. Rejecting loads do not establish a clean bookmark boundary.

```bash
weaver load Warehouse/Operations --stale --fault-tolerant --workspace-config workspace-development.yml
```

Stability-threshold breaches still refuse the load even with `--fault-tolerant`. When a large update or delete is intentional, waive the percentage caps for that single run with `--ignore-stability-threshold`:

```bash
weaver load Warehouse/Operations --name Parcel.StatusEvent --ignore-stability-threshold --workspace-config workspace-development.yml
```

This flag does not waive the reject threshold or null and unique-key checks, change definitions or reset bookmarks. An incremental merge violating an existing unique key is fatal even with fault tolerance. See [rejected data and thresholds](partial-failures.md) and [Load failure policy](../../reference/operation-behaviour/load.md#fault-tolerance) before choosing continuation.

## Rerun validation

Fix the data, runtime or validation issue. Rebuild before running catalogue-mode Test if you edited a validation file (file-mode Test reads local files without recording catalogue history):

```bash
weaver test --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

A failed validation stays failed in Health until a later Test passes.

## Recover a model or Report

Model recovery uses the same project and `workspace-development.yml` bindings as your data items.

A semantic-model refresh is Load work: fix its source, connection or refresh error, then rerun Load. A DAX failure is validation work: fix the model, data or query, then rerun Test. Both appear in the same Health report as your Lakehouse and Warehouse items.

A definition or binding change needs Build instead. Select the model and linked Report through their project, after any source-data Build:

```bash
weaver build --item PowerBI/Parcel --workspace-config workspace-development.yml
weaver load SemanticModel/Parcel --workspace-config workspace-development.yml
weaver test SemanticModel/Parcel --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

These commands assume the Parcel model and Report are in the project and configured. Reports have no separate Load or Test; inspect the Report’s binding and rendering after recovering its model. See [Deploy models and Reports](../../reports/deploy.md) and [Connect a model to source data](../../semantic-models/managed-sources.md).

## Refresh a mirrored baseline

Re-mirror **empties and reconstructs the destination catalogue and every selected destination target**, replacing local materialisations in that boundary. The source items remain untouched. Use it only to replace a mirrored development estate with a fresh source baseline. Run it with the mirror configuration from [Develop using Mirror](../mirror/index.md), not the estate's own configuration. Preview what each destination loses and borrows first; the dry run checks the source and changes nothing:

```bash
weaver mirror --dry-run --workspace-config workspace-mirror.yml
weaver mirror --workspace-config workspace-mirror.yml
```

<!-- cli-capture: {"id": "142-remirror", "title": "Mirror · replace the development baseline"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Mirror · replace the development baseline">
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

  Planning the mirror                                                                                      2.7s
→   Wipe Warehouse/CatalogueDev · 1 action
→   Wipe Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Wipe Warehouse/CatalogueDev · 1 action                                                                 1.0s</span>
→   Warehouse/CatalogueDev · Catalogue: creating schemas · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: creating schemas · 1 action                                        0.0s</span>
→   Warehouse/CatalogueDev · Catalogue: building objects · 24 actions
<span class="terminal-status-green">✓   Wipe Warehouse/OperationsDev · 1 action                                                                1.1s</span>
→   Reconstruct Warehouse/OperationsDev · 2 actions
→   Recreate views over other items in Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Reconstruct Warehouse/OperationsDev · 2 actions                                                        0.3s</span>
<span class="terminal-status-green">✓   Recreate views over other items in Warehouse/OperationsDev · 1 action                                  0.3s</span>
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: building objects · 24 actions                                      3.0s</span>
→   Warehouse/CatalogueDev · Catalogue: updating catalogue definitions · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: updating catalogue definitions · 1 action                          3.9s</span>
→   Warehouse/CatalogueDev · Catalogue: finalising catalogue · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Catalogue: finalising catalogue · 1 action                                    0.6s</span>
→   Recreate catalogue views in Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Recreate catalogue views in Warehouse/OperationsDev · 1 action                                         0.1s</span>
→   Copy procedures and functions into Warehouse/OperationsDev · 1 action
<span class="terminal-status-green">✓   Copy procedures and functions into Warehouse/OperationsDev · 1 action                                  0.4s</span>
→   Warehouse/CatalogueDev · Forking the catalogue and binding items · 1 action
<span class="terminal-status-green">✓   Warehouse/CatalogueDev · Forking the catalogue and binding items · 1 action                            9.7s</span>
  Mirroring                                                                                               18.8s
<span class="terminal-status-green">✓ Mirror                                                                                                  22.8s</span>

Mirror complete
  Catalogue  Warehouse/Catalogue → Warehouse/CatalogueDev
  1 item mirrored
  2 destinations emptied
</code></pre>
</figure>
<!-- /cli-capture -->

Mirror shows its plan before it asks: what each destination loses, what it borrows from the source, and what is kept. Confirm only if that boundary is correct; declining leaves the destinations unchanged.

Any object that had become local in OperationsDev is borrowed again, so its development-only changes are gone. Run Health against the mirror configuration, then Build any project changes that should become local again:

```bash
weaver health --item Warehouse/Operations --workspace-config workspace-mirror.yml
```

## Emptying a target with Wipe { #wipe-only-when-the-desired-state-is-empty }

Wipe empties selected Lakehouses or Warehouses — including unmanaged objects inside them — and **by default also empties the resolved catalogue even if you only name one Warehouse**. No Fabric item itself is deleted, and Reports cannot be wiped. Only use Wipe when you genuinely want those targets empty (not as a rollback for a failed Build or Load).

To empty a single physical target while keeping the catalogue and removing only that target's claims, pass `--unbind` and preview the plan first:

```bash
weaver wipe Warehouse/Operations --unbind --dry-run --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "150-wipe-preview", "title": "Wipe preview · one Warehouse, catalogue kept"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Wipe preview · one Warehouse, catalogue kept">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Wipe (dry run)

<span class="terminal-status-green">✓ Wipe (dry run)                                                                                           0.0s</span>

Wipe plan (dry run) — Workspace Parcel Development

Warehouse/Operations
  Drop, data lost
    every table, view, procedure and function, with their data

Warehouse/Catalogue (catalogue, kept)
  Drop, definition only
    Warehouse/Operations&#x27;s rows in Warehouse/Catalogue, with its load progress (the next load starts from scratch), load and test status
  Keep
    Warehouse/Operations&#x27;s log entries and load statistics

Run weaver wipe without --dry-run to empty these items; --yes skips the confirmation.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

If the plan is the empty state you want, run it without `--dry-run` and confirm:

```bash
weaver wipe Warehouse/Operations --unbind --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "151-wipe", "title": "Wipe · empty Operations and remove its claims"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Wipe · empty Operations and remove its claims">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Wipe (dry run)

<span class="terminal-status-green">✓ Wipe (dry run)                                                                                           0.0s</span>

Wipe plan — Workspace Parcel Development

Warehouse/Operations
  Drop, data lost
    every table, view, procedure and function, with their data

Warehouse/Catalogue (catalogue, kept)
  Drop, definition only
    Warehouse/Operations&#x27;s rows in Warehouse/Catalogue, with its load progress (the next load starts from scratch), load and test status
  Keep
    Warehouse/Operations&#x27;s log entries and load statistics

Empty 1 item(s)? This cannot be undone. [y/N] y

Wipe

→   Wipe Warehouse/Operations · 1 action
<span class="terminal-status-green">✓   Wipe Warehouse/Operations · 1 action                                                                   2.3s</span>
→   Unbind catalogue claims in Warehouse/Catalogue · 1 action
<span class="terminal-status-green">✓   Unbind catalogue claims in Warehouse/Catalogue · 1 action                                              5.6s</span>
  Emptying Warehouse/Operations                                                                            7.9s
<span class="terminal-status-green">✓ Wipe                                                                                                    10.6s</span>

Wipe complete

  Warehouse/Operations        emptied
  Warehouse/Catalogue         catalogue preserved, claims unbound
</code></pre>
</figure>
<!-- /cli-capture -->

Operations is now an empty Warehouse with no Weaver claims; the catalogue still holds Landing and any other items. To bring it back, Build and Load it as on first deployment:

```bash
weaver build --item Warehouse/Operations --workspace-config workspace-development.yml
weaver load Lakehouse/Landing Warehouse/Operations --workspace-config workspace-development.yml
```

The first Build into a just-emptied Warehouse can fail with a Fabric `Snapshot isolation transaction failed` error while the service settles its metadata. Rerun the Build; it reconciles from the state that remains.

Wipe takes physical Fabric item names (not logical Weaver item names). Running Wipe with no target arguments empties the entire estate recorded in the catalogue, including the catalogue itself — always preview with `--dry-run` first. A semantic-model-only Wipe resets the selected model definitions and unbinds their claims while keeping the catalogue and source data intact. Wipe is not transactional, so if a step fails partway through, inspect what changed before retrying.

See [Wipe operation behaviour](../../reference/operation-behaviour/wipe.md) for the exact catalogue, unbinding and confirmation rules.

## Remove a claim without emptying the item

`weaver unbind` removes the catalogue's claims for the named physical items, together with their current load and test state, without changing anything in Fabric. Add `--prune-log` to remove their load and test history as well. See the [Unbind reference](../../reference/operation-behaviour/unbind.md) for scope and confirmation details.

## Verify the result

After any recovery:

1. inspect the operation report and workflow identifier;
2. rerun Health with its normal physical inventory check;
3. rerun Test when recovered data changes validation inputs; and
4. use read-only catalogue history when the command report is not enough.

```bash
weaver health --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
```

Health establishes Weaver's installed and operational state. Tests and domain queries establish whether the recovered data meets its expectations. See [Fault tolerance](fault-tolerance.md) for partial-state reasoning and [Operation behaviour](../../reference/operation-behaviour/index.md) for exact rerun and destructive boundaries.
