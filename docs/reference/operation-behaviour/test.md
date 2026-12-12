# Test behaviour

Test evaluates Tests and Assumptions. Installed runs use catalogue definitions; source/file runs parse and execute selected source validations without installing or recording them. This includes model-owned DAX and Python validation documents, not only one SQL file.

## Selection

Logical items may be positional or use the repeatable legacy `--item` option. Naming none selects every installed item; naming an uninstalled item is an error. See [Shared selection and identity](shared-selection-and-identity.md) for item and validation-name forms.

An installed item-wide run selects every installed Test and Assumption owned by those items. Their data dependencies identify what they inspect; they do not add data objects, validations or other items. Validations are independent, not a data dependency pipeline; findings and node evaluation errors do not stop the rest. Installed runs use configured run-resource limits. Source/file mode is serial by default and uses scheduled execution when `--concurrency N` is supplied; that total cap and resource limits both apply.

Repeatable `--name` values are case-insensitive whole-name regular expressions over `Schema.Object`; every pattern must match. Matches are deduplicated and refer to logical validations, not procedures/modules. Several matching items can contribute validations. Targeted matches collect diagnostic rows; item-wide runs normally collect counts.

Repeatable `--file` selects files, directories or quoted glob patterns and forces source/file mode. `--name` may filter those files. Project-declared files retain their owning items; external single files require exactly one named item. Selected files must belong within any explicit item boundary. Warehouse SQL, Lakehouse Python/Spark SQL and semantic DAX are supported according to item/dialect rules. No catalogue is needed for source/file mode: physical names resolve from configured targets or logical names. `--source` supplies the project folder (current directory/Notebook Resources by default); without a catalogue all selected project validations run in file mode. With a catalogue, `--source` alone does not override installed mode.

## Planning and host requirements

Installed planning reads the catalogue before acquiring target execution capabilities. A declared validation whose generated procedure or module is absent is selected but becomes `invalid` when it cannot run; it is not treated as a pass.

Warehouse validation executes over TDS and does not require a Fabric Environment. A non-dry-run Lakehouse validation started from a desktop requires a configured Fabric Environment with Weaver installed; this check occurs after validations are selected and before dispatch, so a run that selects no Lakehouse validation needs no Environment. Inside a Fabric session, Test uses that session. Dry runs require no Environment.

From a desktop, selecting Lakehouse validations does not hold back Warehouse and DAX validations while Spark starts. Test starts the Spark session in the background, runs and records the Warehouse and DAX validations locally while Spark comes up, then sends only the Lakehouse validations (and any DAX Test whose Expected source is a Lakehouse) to Fabric. Both parts share one workflow and one report, listed in run order. Installed, multi-catalogue and source/file runs all split this way.

A source/file run parses the project/selected files before dispatch. Warehouse SQL runs as a generated batch without leaving a procedure behind; Lakehouse source mode also supports Python validation classes. Semantic DAX Assumptions query the model; DAX Tests also read their supported Expected Lakehouse/Warehouse. Those sources and permissions remain required in file mode. See [DAX validations](../power-bi/validations.md).

## Validation semantics

A Test compares expected and actual relations:

- `missing_count` is rows present on the expected side and absent or different on the actual side;
- `unexpected_count` is rows present on the actual side and absent or different on the expected side; and
- the Test passes only when both counts are zero.

An optional primary key correlates diagnostic rows between the two sides and does not change the pass rule. Key values on each side must be non-null, non-blank and unique; otherwise the Test errors instead of reporting a result.

An Assumption returns rows that violate one condition. It passes when `violation_count` is zero and fails when it is non-zero. It has no expected/actual pair and cannot declare a primary key.

A validation that cannot be evaluated is `invalid`, not a failed data finding and not a zero-count pass. The report retains the execution error.

## Dry run

`--dry-run` resolves installed validations without dispatching them. File dry-run still reads, parses and compiles the selected file. A resolved node is `planned` with `executed` false; a report containing planned nodes exits successfully. The text output lists each item's Tests and Assumptions under **Run** in the [shared dry-run frame](../cli.md#dry-runs); `--json` returns the report.

Dry runs do not create Log or TestStatus records and do not collect diagnostics. A planning or compilation error is a command error rather than a fabricated planned node.

## Outcomes, reports and process status

Each validation is:

- `passed` — it ran and found no discrepancy or violation;
- `failed` — it ran and found discrepancy or violation rows;
- `invalid` — it could not be evaluated; or
- `planned` — dry-run resolution completed without execution.

The run takes the worst selected outcome: `invalid` outranks `failed`, which outranks `passed`; an all-planned run is `planned`. An empty installed selection is `passed`. Counts aggregate Tests and Assumptions separately.

The Python operation returns completed failed/invalid reports as well as passing ones; inspect `succeeded`, `status` and node errors. No `strict` parameter is supported. Planning, configuration or required catalogue-write failures still raise. The CLI renders the returned report and exits `1` for failed/invalid outcomes or command errors; `passed` and `planned` exit `0`.

Diagnostic rows are collected only for `--name` and `--file`. They remain on the local report object and targeted CLI output; they are excluded from the ordinary durable/transported report mapping. No compatibility guarantee is made for the current JSON shape.

## Current state, history and reruns

An executed installed run appends one Log row and updates current TestStatus for every selected validation, then flushes those writes before returning. TestStatus records the validation kind, result, workflow and available failure count. A failed Test records missing plus unexpected rows; a failed Assumption records violations; an invalid validation records an error without presenting a failure count.

Build sets rebuilt validations to pending. Health reports a never-rerun validation or a previously passing validation whose managed data dependency was established later as Amber. Without `--stale`, item-wide and named runs execute what was selected regardless of current Green, Amber or Red state. A rerun replaces current TestStatus for reached validations and appends new history; untouched validations retain their earlier current state.

## Stale selection

`--stale` (Python `stale=True`) runs only the selected validations that Health's Tests section does not call Green:

| Current state | Selected |
| --- | --- |
| never run since it was built, or Pending | yes |
| failed, invalid or blocked | yes, whether or not anything it reads has changed |
| passed, then a managed object it reads was loaded or built again | yes |
| passed, and nothing it reads has changed since | no |

Failure and staleness are separate questions, and either selects a validation, as `load --stale` reruns a failed load. Time alone never makes a result stale, so there is no `--as-of`. A mirrored ancestor's load is read from the Mirror source catalogue.

Items and `--name` bound the selection first: every `--name` pattern must still match an installed validation, and only the non-Green matches run. A selection with nothing stale runs nothing and succeeds, and starts no Spark session.

Stale selection reads recorded results, so it needs catalogue mode. It is refused with `--file`, and without a catalogue. A dry run reports what would run.

Source/file and dry-run invocations write no installed TestStatus or Log evidence. Test publishes no definitions or certification.

Test does not provide a transaction across validations or rollback authored side effects. If validation SQL or Python changes external state before failing, Test does not undo that work; it still records the installed validation outcome when recording succeeds. A catalogue flush failure is an operation failure and may follow completed validation execution.

## Several catalogues

Repeating `--catalogue` (Python `catalogue=[...]`) with more than one value makes one installed run across those catalogues. Catalogue forms, labels and the join are as for [Health](health.md#several-catalogues); item forms, the catalogue that runs when no items are named, and the refusal of a catalogue that cannot be read are as for [Load](load.md#several-catalogues).

Each validation runs in its catalogue's workspace and is recorded in its own catalogue; every record in the run carries one workflow ID. Lakehouse validations use the working workspace's Environment. `--stale` judges each validation against what it reads in every catalogue given, so a load or Build in another catalogue makes a passed validation stale. `--file` is refused with several catalogues, before any work. Testing another team's validations writes to its catalogue; see [Permissions](../permissions.md).

See [`weaver test`](../cli/test.md), [Test documents](../weaver-documents/test.md), [Assumption documents](../weaver-documents/assumption.md), [Health](health.md), and [Catalogue schema](../catalogue-schema.md).
