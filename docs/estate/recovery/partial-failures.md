# Partial failures, rejected data and stability thresholds

A Load can encounter failure at three different levels: one execution node, work ordered around that node, and the estate state left after the run. If you treat them as one all-or-nothing result, you hide the decisions that matter for continuation and recovery.

## A node failure does not erase completed work

An item-wide Load runs the installed dependency graph. When a node fails after its work has been resolved and dispatched, the target and catalogue may already contain effects from that attempt. Earlier nodes also remain completed. Weaver does not roll the operation back as one transaction.

The run option and the failed object's `Fault tolerance` decide what Weaver attempts next:

- without fault tolerance, no new node starts;
- with fault tolerance, independent selected branches continue; and
- beneath the failure, readers run on its last published state (`continue`), are left out of the run (`block`), or the whole run stops (`stop`).

Reading past a failure is deliberate. The reader sees what the failed load last published; Weaver does not pretend that the upstream node succeeded, and the run report names each reader that did this. Declare `block` on an object whose readers must not publish anything built on its last state.

A node that cannot be resolved before dispatch, and a failed endpoint refresh or OneLake publication, always keep their readers out, because Weaver has no data to continue through. Fault tolerance can still run unrelated valid branches.

Selection remains in force throughout. Continuation does not add another item, infer extra named work or repair an invalid installed graph. See [Fault tolerance](fault-tolerance.md) for the conceptual model and [Load behaviour](../../reference/operation-behaviour/load.md) for exact selection and outcomes.

## Rejected input is local to one load

For supported keyed Tables, Weaver can separate unusable incoming rows from rows eligible for reconciliation. Folder loads similarly separate staged files that do not match the Folder's file key.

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

You can declare limits on a keyed Table for the percentage of established target rows that one load would delete or update, together with the target size at which those limits begin to apply. Weaver calculates the proposed change before target mutation. Weaver refuses a change over an active limit without applying the proposed target change through that path.

Stability checks are not row-rejection rules, and `Stability row threshold` does not gate the reject threshold. Fault tolerance does not waive them, and Weaver also refuses an incremental change that would leave a declared unique key invalid, regardless of the fault-tolerance setting. You can waive the stability limits for one run to permit an intended large update/deletion. At the invocation level, `--ignore-stability-threshold` reaches only the selected Load work and waives its declared update/delete percentage limits; it does not change the stored declarations, key checks, selection, bookmarks or fault-tolerance policy.

> **Design background:** [Load mechanics](https://principlesofdataengineering.org/docs/efficient-stable-pipeline/load-mechanics/) frames staging, comparison with the current target, rejects and stability thresholds as separate controls over proposed change. Weaver applies those ideas through the reject and threshold behaviours described here; the reference pages define its exact mechanics.

Set each Table's thresholds from its scale and expected churn: a threshold low enough to catch an accidental replacement may also stop a legitimate backfill, while a high threshold may add no useful guard. Review the proposed change, and use the explicit waiver only when the large update or deletion is the intended operation. See the [Table reference](../../reference/weaver-documents/table.md) and [Python API](../../reference/python/index.md) for exact metadata keys, defaults and API arguments.

## Waive a threshold only for a reviewed large change

Once you have confirmed that the selected change is intended, you can run a narrow invocation such as:

```bash
weaver load Warehouse/Operations --name 'Parcel[.]Status' --ignore-stability-threshold --workspace-config workspace-development.yml
```

This example is not a default recovery recipe. It permits a change that the Table's update/delete limits would otherwise refuse. Whole-name selection and any requested expansion still define the reached scope. Null/unique-key checks are not waived, and partial-state consequences remain. Use the [Load reference](../../reference/operation-behaviour/load.md) for its exact boundary.

## Read the estate as partial state

After a mixed run, inspect each affected branch rather than reading only the top-level result:

1. identify work that completed and may have changed data;
2. distinguish execution failures from work that could not be resolved;
3. find dependants that were pruned and independent work that was never started;
4. inspect reject evidence and target contents for nodes that accepted only part of their input; and
5. use Health and catalogue history to decide what is failed, stale or still established.

Bookmarks advance only after clean successful loads. A tolerated reject can publish accepted data without advancing the bookmark, so a later run still starts from the last clean boundary. A failed node likewise leaves its recorded state available for recovery, and a pruned node keeps the state its last load recorded.

Recovery is a new operation against this partial estate: you correct the source, declaration, credentials or platform condition, then rerun the appropriate scope. Weaver does not resume an invisible transaction or automatically undo useful work from independent branches. See [Fault and outcome vocabulary](../../reference/operation-behaviour/fault-and-outcome-vocabulary.md) for the exact node and run terms used in reports.
