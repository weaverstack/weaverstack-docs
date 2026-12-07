# Fault tolerance

Fault tolerance controls what Weaver does with the rest of a run after one node fails. Completed work stays in place, and the overall run still reports the failure.

When a run stops or continues after a failure, remaining nodes fall into three states:

- **blocked** — cannot run because a required upstream step failed or could not be resolved;
- **independent** — does not depend on the failed step and can still run;
- **pending** — was ready to run, but was never started because fail-fast execution stopped scheduling new work.

> **Design background:** [The fault-tolerance principle](https://principlesofdataengineering.org/docs/quality-reliability/fault-tolerance/) keeps unrelated work moving while reporting failures explicitly rather than hiding a mixed run behind a single pass/fail flag.

## Fail-fast and fault-tolerant execution

In fail-fast mode, Weaver stops scheduling new nodes after the first execution failure: downstream nodes are marked blocked and unrelated unstarted nodes stay pending.

In fault-tolerant mode, Load keeps scheduling independent branches after a failure. Nodes whose upstream could not even be resolved or validated before execution stay blocked, and the overall run still finishes with a failure status if any node failed or was blocked.

Fault tolerance also governs row and file rejection inside a single Table or Folder load: when enabled, Weaver separates rejected rows or files and publishes the valid ones (unless a target-wide error or stability threshold stops the load). See the [Load reference](../../reference/operation-behaviour/load.md) for the exact rules.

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
