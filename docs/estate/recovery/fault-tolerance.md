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

## Thresholds decide whether one object publishes

Within a load, rejected rows or files are kept with their reasons. A fault-tolerant load publishes the rest unless the rejects are more than the object's `Reject percentage threshold` of what it staged (5% by default); over it, the load writes nothing and fails. Delete and update thresholds refuse a load that would change too much of an established Table. A target-invalidating change or another non-recoverable condition fails the load whatever the run option. See [rejected data and thresholds](partial-failures.md) and the [Load reference](../../reference/operation-behaviour/load.md#rejects-and-thresholds) for the exact rules.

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
