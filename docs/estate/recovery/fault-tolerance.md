# Fault tolerance

Fault tolerance controls what Weaver does with the rest of a run after one node fails. Completed work stays in place, and the overall run still reports the failure.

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

Each operation has its own failure policy:

- **Build** always stops on failure rather than offering a fault-tolerant flag. Steps that finished before the failure stay applied in Fabric, and the failed generation is not certified.
- **Load** supports both fail-fast and `--fault-tolerant` execution across the dependency graph and inside individual loads.
- **Test** runs every selected validation independently (since one validation does not feed another). A failed validation means the data failed the check; an `invalid` result means the validation itself could not run. Catalogue mode records outcomes in the catalogue; file mode returns them without writing to the catalogue.
- **Workflow** stops running later commands after an execution failure, even if the failing command itself used `--fault-tolerant`. Test and Health findings are collected across the workflow and cause it to exit non-zero once the sequence finishes, leaving earlier completed steps in place.

## Partial state and recovery

Build, Load, Test and Workflow do not roll back completed steps. After a failure, recorded catalogue state and Health show which objects succeeded, failed, were blocked or are now stale.

To recover, fix the underlying source, code or platform issue and run a new Build, Load or Test against the affected scope. A wide fault-tolerant Load lets unaffected branches keep moving during an incident, and a narrow rerun catches up the broken branch once it is fixed.

See [Fault and outcome vocabulary](../../reference/operation-behaviour/fault-and-outcome-vocabulary.md) for the exact status names, and the [Build](../../reference/operation-behaviour/build.md), [Load](../../reference/operation-behaviour/load.md), [Test](../../reference/operation-behaviour/test.md) and [Workflow](../../reference/operation-behaviour/workflow.md) references for each operation's failure rules.
