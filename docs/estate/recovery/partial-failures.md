# Partial failures, rejected data and stability thresholds

Failures during a Load can happen at three levels: inside a single node (rejected rows or a stability threshold), across the graph around a failed node, and in the state left behind once the run finishes.

## A node failure does not erase completed work

An item-wide Load follows the installed dependency graph without wrapping the whole run in a transaction. Earlier completed nodes stay in place, and a node that fails partway through execution may also have written partial state before failing.

The run option and the failed object's `Fault tolerance` decide what Weaver attempts next:

- without fault tolerance, no new node starts;
- with fault tolerance, independent selected branches continue; and
- beneath the failure, readers run on its last published state (`continue`), are left out of the run (`block`), or the whole run stops (`stop`).

Reading past a failure is deliberate. The reader sees what the failed load last published; Weaver does not pretend that the upstream node succeeded, and the run report names each reader that did this. Declare `block` on an object whose readers must not publish anything built on its last state.

A node that cannot be resolved before dispatch, and a failed endpoint refresh or OneLake publication, always keep their readers out, because Weaver has no data to continue through. Fault tolerance can still run unrelated valid branches.

Selection rules stay unchanged in fault-tolerant mode: Weaver only runs nodes inside your selected scope. See [Fault tolerance](fault-tolerance.md) for the overview and [Load behaviour](../../reference/operation-behaviour/load.md) for the exact selection and outcome rules.

## Rejected input is local to one load

For keyed Tables, Weaver can separate invalid incoming rows (such as null or duplicate keys) from valid rows. Folder loads similarly separate staged files that do not match the Folder's file key.

Without fault tolerance, any such reject refuses that object's reconciliation before Weaver modifies its target through that path. Reject evidence remains available for diagnosis. With fault tolerance, Weaver excludes the rejected rows or files and publishes the accepted input, as long as the rejects are no more than the object's `Reject percentage threshold` of what it staged. The default is 5%: one bad row in 20 is tolerated, one in 10 is not. Over the threshold the load writes nothing and fails, exactly as a stability breach does. A tolerated reject does not make the input valid; it records that only part of the proposed input was applied.

Without fault tolerance, one rejected row is enough. `Exercise.SmallReject` stages 101 rows, one of them with no key, so this Load refuses it and leaves the Table unchanged; the [fault-tolerant run](fault-tolerance.md#what-a-run-reports) publishes the other 100 rows:

<!-- cli-capture: {"id": "205-intolerant-reject", "title": "Load without fault tolerance · one rejected row refuses the load"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load without fault tolerance · one rejected row refuses the load">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                           3.4s
Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                          0.0s
→   Load Warehouse/Operations/Exercise.SmallReject
<span class="terminal-status-red">✗   Load Warehouse/Operations/Exercise.SmallReject                         2.6s</span>
  Execute                                                                  2.6s
  Record what the run did                                                  1.0s
<span class="terminal-status-red">✗ Load                                                                     7.1s</span>

<span class="terminal-status-red">error: Load failed for Warehouse/Operations/Exercise.SmallReject; Load summary: 1 failed</span>
  Workflow: [workflow-id]
<span class="terminal-status-red">load failed: Warehouse/Operations</span>

<span class="terminal-status-red">  ✗ failed                   load:Warehouse/Operations/Exercise.SmallReject  (read 101, +0 ~0 -0 !1)</span>
<span class="terminal-status-red">      error: load:Warehouse/Operations/Exercise.SmallReject refused the load: 1 of 101 rows were rejected; without fault tolerance any reject refuses the load, so the target was not modified</span>

Load summary
    0 succeeded
<span class="terminal-status-red">    1 failed</span>
  Rows
    read                 101
    inserted               0
    updated                0
    deleted                0
    rejected               1

  Workflow: [workflow-id]
</code></pre>
</figure>
<!-- /cli-capture -->

Set the threshold from what a partial result means for that object. `0` suits a Table that must never publish a partial result; a feed that routinely carries a few malformed rows may need more than 5%. Nothing waives the reject threshold for one run: fix the source, or change the declaration and rebuild.

The reject threshold and graph continuation answer different questions:

- **the threshold** decides whether accepted input from one node may be published alongside rejects;
- **fault tolerance** decides which other selected nodes may be attempted after a node failure.

A tolerated reject does not hold back a downstream node. A refused load is a node failure and follows its `Fault tolerance`.

## Stability thresholds guard target-wide change

On a keyed Table, you can cap the percentage of existing rows a single Load is allowed to update or delete, along with a minimum target size before those caps kick in. Weaver checks the proposed change before touching the target and refuses the load if it exceeds the limit.

Stability checks are not row-rejection rules, and `Stability row threshold` does not gate the reject threshold. Fault tolerance does not waive them, and Weaver also refuses an incremental change that would leave a declared unique key invalid, regardless of the fault-tolerance setting. You can waive the stability limits for one run to permit an intended large update/deletion. At the invocation level, `--ignore-stability-threshold` reaches only the selected Load work and waives its declared update/delete percentage limits; it does not change the stored declarations, key checks, selection, bookmarks or fault-tolerance policy.

Tune each Table's thresholds to its size and normal churn — too tight and legitimate backfills fail; too loose and accidental wipes slip through. See the [Table reference](../../reference/weaver-documents/table.md) and [Python API](../../reference/python/index.md) for the metadata keys, defaults and API arguments.

## Waiving a threshold for an intentional large change { #waive-a-threshold-only-for-a-reviewed-large-change }

Once you have verified that a large update or delete is intentional, narrow the command to the affected Table and pass `--ignore-stability-threshold`:

```bash
weaver load Warehouse/Operations --name 'Parcel[.]StatusEvent' --ignore-stability-threshold --workspace-config workspace-development.yml
```

Use this flag only for reviewed bulk changes — it bypasses the Table's update and delete percentage limits for the selected scope, while keeping null and unique-key checks in place. See [Load behaviour](../../reference/operation-behaviour/load.md) for the full rules.

## Read the estate as partial state

After a mixed run, inspect each branch rather than stopping at the top-level exit code:

1. identify work that completed and may have changed data;
2. distinguish execution failures from work that could not be resolved;
3. find dependants that were pruned and independent work that was never started;
4. inspect reject evidence and target contents for nodes that accepted only part of their input; and
5. use Health and catalogue history to decide what is failed, stale or still established.

Bookmarks advance only after clean successful loads. A tolerated reject can publish accepted data without advancing the bookmark, so a later run still starts from the last clean boundary. A failed node likewise leaves its recorded state available for recovery, and a pruned node keeps the state its last load recorded.

To recover, fix the underlying source, declaration, credentials or platform issue, then rerun just the affected scope. See [Fault and outcome vocabulary](../../reference/operation-behaviour/fault-and-outcome-vocabulary.md) for the exact status names used in reports.

## Further reading

- [Load mechanics](https://principlesofdataengineering.org/docs/efficient-stable-pipeline/load-mechanics/) in *Principles of Data Engineering* — why staging, comparison, rejects and stability thresholds act as separate safeguards over proposed target changes.
