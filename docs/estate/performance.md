# Investigate performance and scale

A slow run usually spends its time in one of three places: processing rows, waiting on Fabric services, or repeating setup. Raising concurrency helps when independent branches are queued up, but it will not speed up a linear dependency chain or a slow query. Use Weaver's run reports and timings to find the bottleneck before changing settings.

## 1. Keep the comparison fixed

Hold the workload steady while comparing runs: same Weaver version, Fabric capacity, selected items, source and target state, run mode and concurrency limits, changing one setting at a time. Compare like with like — an initial full Load, a no-op Load and an incremental Load do very different amounts of work.

Use normal operation reports to identify attempted, succeeded, failed and pruned work. A short run that omitted necessary work is not a performance improvement.

## 2. Separate work, waits and overhead

Pass `--timings` to `weaver session` or `weaver workflow` to print Fabric access timings when the command exits:

```bash
weaver session --workspace-config workspace-development.yml --timings
```

Inside the Session, run the command you are investigating, then exit to see the timing breakdown. You can also time a workflow such as `verify` from [workflows](automation-and-deployment/index.md#turn-the-accepted-sequence-into-a-workflow):

```bash
weaver workflow verify --workspace-config workspace-development.yml --timings
```

`--timings` is an option on `session` and `workflow` (not on `load`). For catalogue-backed runs, combine the per-node run summary with `_.Log` and `_.LoadStatistic` alongside current Health.

Use the breakdown to decide where to look next:

| Observation | Check next |
| --- | --- |
| Long row-processing nodes | Change volume, incremental query shape, source access and target reconciliation |
| Ready work waiting for a lane | Dependency shape and concurrency limits |
| Long endpoint or readiness waits | Which tables are read through that endpoint and current service readiness |
| Many tiny nodes with little row movement | Repeated session, metadata, storage and scheduling overhead |
| A node failed or was pruned | Correct that condition before treating its short runtime as evidence |

## 3. Shape the table and change volume

Before adding concurrency lanes, reduce how much data each slow node reads and rewrites:

- **Load incrementally where sources grow over time:** use consumer bookmarks and audit timestamps so each run reads only what changed since the last clean load. See [Incremental loading](../reference/incremental-loading.md).
- **Exclude volatile columns from change detection:** if a source carries an extraction timestamp or batch column that changes on every run even when business values did not, declare `Comparison exclusions` so Weaver skips rewriting unchanged rows and downstream consumers do not reprocess them. See [Tracking changes](../reference/track-changes.md).
- **Cluster large Tables on filter and join keys:** declare `Cluster by` (up to four columns, including Weaver's audit timestamps) on Lakehouse and Warehouse Tables. Changing only `Cluster by` does not rebuild the Table or impact its readers—the next Load applies or updates the clustering. Tracked Tables (`Track changes: true`) default to clustering on their delete timestamp so current-row queries prune ended rows. See [Table reference](../reference/weaver-documents/table.md).

## 4. Tune the bottleneck { #3-adjust-the-work-not-just-the-lane-count }

Independent nodes can run in parallel, subject to their dependencies and Fabric service limits. Use [Control concurrency](concurrency.md) to adjust either the overall `--concurrency` cap or the per-resource limits for the constrained engine.

Weaver already reuses setup within a run, batches metadata reads where possible, and waits for SQL endpoint readiness only for Tables that downstream queries actually read. For semantic models, the run report includes both the upstream source loads and the model refresh in the same graph so you can see which side took the time.

## A measured estate

In a synthetic benchmark of around 3,000 objects on an F64 capacity (one Lakehouse and two Warehouses), the initial full Load took about an hour and subsequent incremental Loads finished in under 15 minutes, inserting roughly 4 billion rows across layers. Treat those figures as a reference point for that specific workload rather than an SLA — your timings depend on your own data volume, queries and capacity.

## Related tasks

- [Limit simultaneous work](concurrency.md).
- [Run only the relevant part](selective-runs/index.md).
- [Inspect row auditing and operational history](catalogue-and-health/row-auditing.md).
