# Fault tolerance

Fault tolerance controls what Weaver attempts after part of an operation fails. It does not make failed work successful, erase completed work or turn an operation into a transaction.

A fault is anything that keeps a load from publishing everything it staged: an error, a stability breach, or rejected rows or files. Two decisions follow from it, and Weaver keeps them apart:

- **thresholds** on each Table and Folder decide whether that one object publishes; and
- **fault tolerance** decides what its failure does to the rest of the run.

Weaver distinguishes three kinds of remaining work after a failure:

- **pruned work** sits beneath the failure and was left out of the run, so nothing was recorded for it;
- **independent work** does not depend on the failure and may still be able to run;
- **pending work** was otherwise runnable but was not started after the run stopped.

These distinctions describe the state left by an operation, not just its terminal message.

> **Design background:** [The fault-tolerance principle](https://principlesofdataengineering.org/docs/quality-reliability/fault-tolerance/) treats containment as preserving usable work while surfacing failures clearly. Weaver represents that containment through pruned, independent, pending, failed and completed states rather than treating a mixed result as success.

## Choose what a failure does

A Load without `--fault-tolerant` stops at the first failure: nothing new starts, work already running finishes, and any rejected row or file refuses its load.

A fault-tolerant Load lets each Table and Folder say what its own failure does, with `Fault tolerance`:

- **`continue`**, the default when nothing is declared: its readers run on what it last published, and the run report names each one that did. Use it when yesterday's data is still useful to the readers.
- **`block`**: everything beneath it is left out of the run, and independent branches complete. Use it when readers must not publish anything built on a failed input, such as a ledger or a regulatory return.
- **`stop`**: nothing new starts anywhere in the run. Use it for a load whose failure means the rest of the run is not worth doing.

The run option can make a declaration stricter, never looser. A failed endpoint refresh or OneLake publication, or work that could not be resolved, always keeps its readers out, because they would read data that is not there. Tests and Assumptions are never left out; they check the data as its loads last published it, which is how a failure shows up as a finding.

The final operation still reports the failure. A run in which some work succeeded and some failed or was pruned leaves partial state rather than being converted into success. Health shows a pruned chain as Amber, naming the failed load it waits on.

## What a run reports

The run below loaded a whole project with `--fault-tolerant`. Two of its Tables declare `block`. This is one of them: a hundred generated rows, with the first ten delivered twice, so a tenth of what it stages shares a key:

```sql title="Warehouse/Operations/Exercise.DuplicateKey.sql"
/*
Table ID: Exercise.DuplicateKey
Description: A hundred generated rows with the first ten delivered twice, so 10% of what it stages shares a key.
Lineage: Generated from two digit lists.
Primary key: ID
Fault tolerance: block
*/
with n as (
    select a.n * 10 + b.n as id
    from (values (0),(1),(2),(3),(4),(5),(6),(7),(8),(9)) a(n)
    cross join (values (0),(1),(2),(3),(4),(5),(6),(7),(8),(9)) b(n)
)
select cast(n.id as int) as [ID], cast(n.id * 2 as int) as [Value] from n
union all
select cast(n.id as int) as [ID], cast(n.id as int) as [Value] from n where n.id < 10
```

`Exercise.DuplicateKey` and the Lakehouse Table `Exercise.Reading` each rejected 9.1% of what they staged, over the default 5% threshold, so each refused its load and wrote nothing. Because both declare `block`, the loads that read them were pruned: listed as `pruned`, not run, and recorded nowhere. Three other loads rejected one row or file each, within the threshold, published the rest and report `succeeded_with_rejects`. The rest of the run, which does not read either failure, completed. The progress lines for the run's 301 loads are omitted:

<!-- cli-capture: {"id": "203-fault-tolerant-load", "title": "Fault-tolerant Load · two refusals, their readers pruned"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Fault-tolerant Load · two refusals, their readers pruned">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                           2.8s
Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing
  Warehouse/Operations

  Build run graph                                                          0.0s
  Wait for Spark session                                                  42.0s
[598 progress lines omitted]
  Execute                                                                 5m24s
  Record what the run did                                                  0.0s
<span class="terminal-status-red">✗ Load                                                                    6m23s</span>

load partially_succeeded: Lakehouse/Landing, Warehouse/Operations

<span class="terminal-status-green">  ✓ succeeded_with_rejects   load:Lakehouse/Landing/Files/Exercise.LandingCsv  (read 21, +0 ~0 -0 !1)</span>
<span class="terminal-status-amber">      warning: load:Lakehouse/Landing/Files/Exercise.LandingCsv rejected 1 of 21 staged files and loaded the rest</span>
<span class="terminal-status-red">  ✗ failed                   load:Lakehouse/Landing/Tables/Exercise.Reading  (read 220, +0 ~0 -0 !20)</span>
<span class="terminal-status-red">      error: load:Lakehouse/Landing/Tables/Exercise.Reading refused the load: 20 of 220 rows were rejected, 9.1%, over the 5% reject threshold; the target was not modified</span>
    pruned                   load:Lakehouse/Landing/Tables/Exercise.ReadingDaily
<span class="terminal-status-red">      warning: Not run, and nothing recorded: Lakehouse/Landing/Tables/Exercise.Reading failed</span>
<span class="terminal-status-green">  ✓ succeeded_with_rejects   load:Lakehouse/Landing/Tables/Exercise.ReadingSmall  (read 201, +0 ~0 -0 !1)</span>
<span class="terminal-status-amber">      warning: load:Lakehouse/Landing/Tables/Exercise.ReadingSmall rejected 1 of 201 rows and loaded the rest</span>
    pruned                   load:Warehouse/Operations/Exercise.DailyReadingSummary
<span class="terminal-status-red">      warning: Not run, and nothing recorded: Lakehouse/Landing/Tables/Exercise.Reading failed</span>
<span class="terminal-status-red">  ✗ failed                   load:Warehouse/Operations/Exercise.DuplicateKey  (read 110, +0 ~0 -0 !10)</span>
<span class="terminal-status-red">      error: load:Warehouse/Operations/Exercise.DuplicateKey refused the load: 10 of 110 rows were rejected, 9.1%, over the 5% reject threshold; the target was not modified</span>
    pruned                   load:Warehouse/Operations/Exercise.DuplicateKeyReader
<span class="terminal-status-red">      warning: Not run, and nothing recorded: Warehouse/Operations/Exercise.DuplicateKey failed</span>
<span class="terminal-status-green">  ✓ succeeded_with_rejects   load:Warehouse/Operations/Exercise.SmallReject  (read 101, +0 ~0 -0 !1)</span>
<span class="terminal-status-amber">      warning: load:Warehouse/Operations/Exercise.SmallReject rejected 1 of 101 rows and loaded the rest</span>

Load summary
<span class="terminal-status-green">  293 succeeded</span>
<span class="terminal-status-green">    3 succeeded with rejects</span>
<span class="terminal-status-red">    2 failed</span>
    3 pruned beneath a failure
  Rows
    read           7,023,559
    inserted               0
    updated                1
    deleted                0
    rejected              32
  Files
    read                  28
    inserted               2
    updated                5
    deleted                0
    rejected               1

  Workflow: [workflow-id]
</code></pre>
</figure>
<!-- /cli-capture -->

The command exits `1`, because the run only partially succeeded. [Health](../catalogue-and-health/state-and-health.md) then reports both refusals as Red, with the recorded reason under each, and each pruned reader as Amber, naming the failed load it waits on.

Without `--fault-tolerant`, the first failure stops the run. This run selected `Exercise.DuplicateKey`, `Exercise.WithinGroup` and the reader of `Exercise.WithinGroup` with one lane. `Exercise.WithinGroup` loaded; `Exercise.DuplicateKey` refused its ten rejected rows; and the reader, which reads only `Exercise.WithinGroup` and had not started, was left `pending`:

<!-- cli-capture: {"id": "204-stopped-load", "title": "Load without fault tolerance · a refusal stops the run"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load without fault tolerance · a refusal stops the run">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                           3.0s
Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                          0.0s
→   Load Warehouse/Operations/Exercise.WithinGroup
<span class="terminal-status-green">✓   Load Warehouse/Operations/Exercise.WithinGroup  (read 2, +0 ~0 -0 !0)  3.7s</span>
→   Load Warehouse/Operations/Exercise.DuplicateKey
<span class="terminal-status-red">✗   Load Warehouse/Operations/Exercise.DuplicateKey                        2.3s</span>
  Execute                                                                  6.1s
  Record what the run did                                                  4.5s
<span class="terminal-status-red">✗ Load                                                                    13.7s</span>

<span class="terminal-status-red">error: Load failed for Warehouse/Operations/Exercise.DuplicateKey; Load summary: 1 succeeded, 1 failed, 1 pending</span>
  Workflow: [workflow-id]
load partially_succeeded: Warehouse/Operations

<span class="terminal-status-red">  ✗ failed                   load:Warehouse/Operations/Exercise.DuplicateKey  (read 110, +0 ~0 -0 !10)</span>
<span class="terminal-status-red">      error: load:Warehouse/Operations/Exercise.DuplicateKey refused the load: 10 of 110 rows were rejected; without fault tolerance any reject refuses the load, so the target was not modified</span>
<span class="terminal-status-amber">    pending                  load:Warehouse/Operations/Exercise.WithinGroupReader</span>

Load summary
<span class="terminal-status-green">    1 succeeded</span>
<span class="terminal-status-red">    1 failed</span>
<span class="terminal-status-amber">    1 pending</span>
  Rows
    read                 112
    inserted               0
    updated                0
    deleted                0
    rejected              10

  Workflow: [workflow-id]
</code></pre>
</figure>
<!-- /cli-capture -->

## Thresholds decide whether one object publishes

Within a load, rejected rows or files are kept with their reasons until the next Build. A fault-tolerant load publishes the rest unless the rejects are more than the object's `Reject percentage threshold` of what it staged (5% by default); over it, the load writes nothing and fails. Delete and update thresholds refuse a load that would change too much of an established Table. A target-invalidating change or another non-recoverable condition fails the load whatever the run option. See [rejected data and thresholds](partial-failures.md) and the [Load reference](../../reference/operation-behaviour/load.md#rejects-and-thresholds) for the exact rules.

## Policies belong to operations

Build, Load and Test do not share one universal failure policy.

Build does not offer Load's fault-tolerant execution mode. Installation work completed before a Build failure can remain physically applied, while Weaver does not certify unsuccessful installation as a successful generation.

Test attempts validations in its selection. Catalogue mode records outcomes; source/file mode returns outcomes without catalogue records. A failed validation is a finding about the data; a validation that could not run is a different condition. One validation does not produce data needed by another, so Test does not use Load's dependency continuation policy.

A Workflow adds another boundary. An execution failure stops later commands even when the command used fault-tolerant execution internally. Weaver collects Test and Health findings while the sequence continues, and they make the completed workflow unsuccessful. Earlier effects remain applied.

## Partial state and recovery

Weaver does not apply operation-wide rollback to Build, Load, Test or Workflow execution. Completed work remains completed, and a failing unit can leave operation-specific partial effects. Recorded outcomes and Health show what was established, failed, blocked or left stale.

Recovery is a new operation against that remaining state: you correct the source or platform condition, inspect the affected estate, then rerun the appropriate Build, Load or Test. A retry does not resume an invisible transaction; Weaver reconciles or executes from the state now present.

This is why you choose a failure policy together with a selection. A broad fault-tolerant Load can preserve progress on unrelated branches, while a narrow rerun can target recovery after the cause is fixed.

See [Fault and outcome vocabulary](../../reference/operation-behaviour/fault-and-outcome-vocabulary.md) for exact outcomes and operation-specific barriers. The [Build](../../reference/operation-behaviour/build.md), [Load](../../reference/operation-behaviour/load.md), [Test](../../reference/operation-behaviour/test.md) and [Workflow](../../reference/operation-behaviour/workflow.md) references define their precise failure behaviour.
