# Partial failures, rejected data and stability thresholds

Failures during a Load can happen at three levels: inside a single node (rejected rows or a stability threshold), across the graph around a failed node, and in the state left behind once the run finishes. Understanding each level makes it much easier to decide when to continue a run and how to recover.

## A node failure does not erase completed work

An item-wide Load follows the installed dependency graph without wrapping the whole run in a transaction. Earlier completed nodes stay in place, and a node that fails partway through execution may also have written partial state before failing.

Your execution policy controls what runs next:

- **Fail-fast** stops scheduling any new nodes after a failure.
- **Fault-tolerant** keeps running independent selected branches, and can still attempt a selected downstream node after an upstream execution failure has finished.

When a downstream node runs after an upstream execution failure, it reads whatever state the upstream table currently holds (the upstream failure is still recorded). Use that mode when downstream work still produces useful output or diagnostics from the existing data.

If a node fails before execution even starts — for example, because it cannot be resolved or validated — its downstream nodes stay blocked even in fault-tolerant mode, while unrelated valid branches still run.

Selection rules stay unchanged in fault-tolerant mode: Weaver only runs nodes inside your selected scope. See [Fault tolerance](fault-tolerance.md) for the overview and [Load behaviour](../../reference/operation-behaviour/load.md) for the exact selection and outcome rules.

## Rejected input is local to one load

For keyed Tables, Weaver can separate invalid incoming rows (such as null or duplicate keys) from valid rows. Folder loads similarly separate staged files that do not match the Folder's file key.

In fail-fast mode, any rejected row or file stops that object's load before the target changes, leaving the reject details available to inspect. In fault-tolerant mode, Weaver sets the rejected rows or files aside, publishes the valid input, and records that rejects occurred.

Both controls use `--fault-tolerant`, but they act at different levels:

- **Input tolerance** decides whether valid rows or files from one node are published alongside rejects.
- **Graph continuation** decides which other nodes run after a node fails.

A tolerated reject does not block downstream nodes. An untolerated reject fails the node and triggers the graph policy.

## Stability thresholds guard target-wide change

On a keyed Table, you can cap the percentage of existing rows a single Load is allowed to update or delete, along with a minimum target size before those caps kick in. Weaver checks the proposed change before touching the target and refuses the load if it exceeds the limit.

Stability thresholds are separate from row rejection: `--fault-tolerant` does not bypass them, and incremental loads that would leave a unique key invalid are always refused too. When a large update or delete is genuinely intended, pass `--ignore-stability-threshold` to waive the percentage caps for that one Load (null and unique-key checks still apply).

> **Design background:** [Load mechanics](https://principlesofdataengineering.org/docs/efficient-stable-pipeline/load-mechanics/) treats staging, comparison, rejects and stability thresholds as separate safeguards over proposed target changes.

Tune each Table's thresholds to its size and normal churn — too tight and legitimate backfills fail; too loose and accidental wipes slip through. See the [Table reference](../../reference/weaver-documents/table.md) and [Python API](../../reference/python/index.md) for the metadata keys, defaults and API arguments.

## Waiving a threshold for an intentional large change { #waive-a-threshold-only-for-a-reviewed-large-change }

Once you have verified that a large update or delete is intentional, narrow the command to the affected Table and pass `--ignore-stability-threshold`:

```bash
weaver load Warehouse/Operations --name 'Parcel[.]Status' --ignore-stability-threshold --workspace-config workspace-development.yml
```

Use this flag only for reviewed bulk changes — it bypasses the Table's update and delete percentage limits for the selected scope, while keeping null and unique-key checks in place. See [Load behaviour](../../reference/operation-behaviour/load.md) for the full rules.

## Read the estate as partial state

After a mixed run, inspect each branch rather than stopping at the top-level exit code:

1. Check which nodes completed and updated their targets.
2. Distinguish execution failures from pre-execution resolution failures.
3. Note which downstream nodes were blocked and which independent nodes were never started.
4. Inspect reject details for nodes that published only part of their input.
5. Check Health and catalogue history to see what is failed, stale or current.

Bookmarks only advance after a clean load. A load with tolerated rejects may publish valid rows without advancing the bookmark, so the next run still starts from the last clean timestamp.

To recover, fix the underlying source, declaration, credentials or platform issue, then rerun just the affected scope. See [Fault and outcome vocabulary](../../reference/operation-behaviour/fault-and-outcome-vocabulary.md) for the exact status names used in reports.
