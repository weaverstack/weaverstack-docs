# State and Health

Build, Load and Test leave different kinds of evidence in the Weaver catalogue. Health reads that evidence to answer one question: what condition is the installed estate in now?

Health does not read unbuilt project source, execute data work or run validations. It is a view of installed and operational state, optionally checked against the physical objects in Fabric.

One Health report covers the managed estate, including Lakehouse and Warehouse data, registered semantic-model refreshes and installed DAX validations. Run it without an item selector to see that shared state:

```bash
weaver health --workspace-config workspace-config.yml
```

A model refreshed before its source changes is now behind, even if that refresh succeeded. A DAX Test that passed before the model refreshed is likewise stale. The shared graph lets Health expose those relationships. Reports use their model’s data rather than having a separate Load or Test.

## Three views of the estate

A Health report separates three concerns:

- **Load** — whether recorded Tables, Folders and registered semantic-model refreshes have been processed and remain fresh enough to use.
- **Tests** — whether each installed Test and Assumption has run against the data it now depends on.
- **Build** — whether the catalogue's installed claims are internally consistent and, when inventory is read, agree with the physical estate.

The distinction matters because each concern has a different recovery path. A Table can be installed correctly but need loading. Its data can be current while a Test has not run. A recent successful Load does not repair an inconsistent installation.

## Green, Amber and Red

Each section, and the report as a whole, is classified as **Green**, **Amber** or **Red**. The overall status is the worst section status.

**Green** means the assessed subjects have no current finding. Loads have been processed and are fresh, validations have passed since their dependencies last changed, and the installed catalogue is consistent with the evidence Health inspected.

**Amber** means the estate needs work but does not currently record a failure for that subject. Common examples are a Table that has not loaded since Build, a load that completed with rejected rows, data older than the chosen freshness point, a Table pruned beneath a failed upstream load (`load_ancestor_unestablished`, naming the failed ancestor), or a Test whose inputs changed after it passed.

**Red** means the current state records a failure or contradiction. A failed or errored Load, a failed, errored or blocked validation, or Build state that claims an installation which cannot be resolved or (when inventory is enabled) cannot be found in the expected physical form is Red.

## Findings carry the recorded reason

When a Load or validation fails, errors or is pruned beneath an upstream failure, Health surfaces the detail the catalogue already recorded—the error message from `_.Log`, validation rule descriptions and discrepancy counts, and the failed ancestor (`caused_by`)—directly in the report and its JSON output. You do not need to query `_.Log` by hand to see why a finding is Amber or Red. On a Green estate, Health reads no `_.Log` rows.

## Stale is not failed

A stale object may have completed successfully before becoming out of date. Age can make a Load stale, but dependency order can do so as well: when an upstream object is established after its consumer, the consumer is stale even if both last ran successfully.

Tests use the same idea without an age threshold. A passing Test becomes stale when managed data it reads is established later. It needs to run again; the earlier result did not become a failed result.

A failure says that attempted work did not succeed. Staleness says that previously established state no longer describes the current dependency generation. This is why Amber and Red lead to different diagnoses and often different reruns.

## Build consistency is installed consistency

Build health checks the estate recorded in the catalogue. It can expose missing certifications, unresolved installed dependencies, ambiguous physical claims and certified objects absent from inventory.

It does not compare that estate with files you have edited since the last Build. Health cannot see an unbuilt source change; run Build first to make that generation part of the installed estate.

## Health is a read

Health leaves the estate unchanged. It assembles its result from installed declarations, current Load and Test state, dependency relationships and optional physical inventory. In a mixed mirrored estate, borrowed objects take their current Load state from the source catalogue while local objects use destination state.

When you select items, Health narrows what it reports, but it still follows the managed ancestors it needs to judge freshness for those subjects. The result is therefore a current estate view rather than a replay of one command or workflow. A partially updated estate can contain state established by several earlier runs.

Use the [Health operation reference](../../reference/operation-behaviour/health.md) for exact selection, freshness, inventory, result and exit behaviour. [Reading the catalogue](../../reference/catalogue-tour.md) explains where the underlying current state and history are recorded.
