# Health behaviour

Health reads installed operational state. It does not read project source, execute authored Build, Load or Test work, publish certification, or change the estate.

A Health invocation reads catalogue tables, matching current Load statistics, optional mirrored Load state and optional physical inventories at several points during the invocation. The report is not an atomic snapshot across those sources. `generated_at` is when the operation began; rerunning performs new reads and may produce a different result.

## Selection and evidence

Repeatable `--item ITEM` selects installed logical items. Naming none selects every physical target bound by catalogue installations. A named item without an installation is a command error. Health has no object, file or physical-target selector; see [Shared selection and identity](shared-selection-and-identity.md).

Selection bounds reported subjects and inventory reads. Managed ancestry outside the selection is still read when deciding whether a selected Load or validation is behind its sources.

Health reads:

- catalogue installations, Registry certification, Table, Folder and Test dictionaries, dependencies, Shortcuts and mirror records;
- current LoadStatus and TestStatus;
- only LoadStatistic rows matching the workflow and logical identity in current LoadStatus;
- only the Log rows behind a current LoadStatus or TestStatus row (same task, workflow, schema and object) whose result is not Succeeded or Skipped, or whose details record `load_ancestor_unestablished`, for [finding detail](#finding-detail); and
- by default, physical inventory for selected targets.

Older Log and LoadStatistic rows remain history but are not the current Health activity window. A partial run may leave current objects correlated with different workflows; blocked work can have current status without a LoadStatistic row.

For borrowed objects, current Load state and matching statistics come from the configured source catalogue. The destination catalogue still supplies topology, validation and Build evidence. The configured source may be in another workspace. If borrowed objects exist but no source catalogue can be resolved, Health fails rather than using copied state as current.

## Inventory and host boundaries

With inventory enabled, Warehouse objects are read over TDS and Lakehouse storage objects through OneLake. Health does not start Spark or Livy and accepts no Environment option. Lakehouse Views are not reported missing merely because storage inventory cannot enumerate them. SemanticModel/Report targets request no Warehouse/OneLake physical inventory; Health uses recorded catalogue evidence for them. It requires a catalogue and does not report a catalogue-free refresh as persisted health.

`--no-inventory` skips physical reads. Build health can then report catalogue contradictions but cannot establish that certified objects are physically present. For one catalogue, authentication, catalogue, mirror-source and inventory-read failures are command errors; Health does not turn them into Red findings. With several catalogues, a catalogue's read failure is reported in its place; see [Several catalogues](#several-catalogues).

## Status aggregation

The severity order is **Green**, **Amber**, **Red**. A section with no findings is Green. Each section is its worst finding, and the overall report is its worst section.

### Load

Installed Tables, Folders and registered semantic-model refresh roots are Load subjects. Views and generated runtime artefacts are not, although a View's Build-established time can affect descendants.

- **Green:** the current installed generation was processed successfully, is not older than `as_of`, and is not behind a managed ancestor.
- **Amber:** no load has processed the object since Build; the latest result contains tolerated rejects or another non-failure state; the last clean completion is older than `as_of`; a managed ancestor's latest load failed, errored or was blocked, or has not run in its current generation (`load_ancestor_unestablished`); or a managed ancestor was established later.
- **Red:** the current result is failed, errored or blocked.

A Load run records nothing for a load it [pruned](load.md#fault-tolerance) beneath a failure, so that load keeps its last real outcome. Health reads the pruned chain from ancestry: each load beneath the failed one is Amber `load_ancestor_unestablished`, and its `detail.caused_by` names the failed ancestor. A load that ran on a failed load's last published state reads the same way.

Load times are not compared between members of a dependency cycle, because each reads what another last loaded. A member's own failed, Pending or overdue state is still reported, and a member that has processed nothing makes the others Amber.

After a static object has established its load-once state, its own age and ancestor-freshness checks are exempt. Its latest lifecycle touch can still affect descendant freshness. A static object that has never loaded is Amber.

### Tests

Installed Tests and Assumptions are Tests subjects.

- **Green:** the latest installed execution passed and no managed data dependency was established later.
- **Amber:** the validation has not run since Build, has another non-failure current state, or passed before a managed dependency was established again.
- **Red:** the latest execution failed, errored or was blocked.

Elapsed time alone does not make a validation Amber. Test findings may carry missing and unexpected counts; Assumption findings may carry a violation count.

### Build

Build health checks installed-state consistency, not unbuilt project source. Red findings include:

- a declared Table or Folder without matching Registry certification;
- a validation declaration without its installed executable/semantic validation definition;
- an unresolved installed dependency;
- more than one logical installation claiming one physical address; and
- when inventory is enabled, a certified object absent from its expected local or borrowed physical form.

Objects that read one another form a dependency cycle. Each cycle with a selected member is a Green `dependency_cycle` finding naming its members; it does not change the section's colour. Build has no Amber classification: the contradictions above are Red.

## `as_of` and dependency freshness

`--as-of` is the oldest acceptable Load completion time. It accepts an ISO-8601 instant with a time zone, normalises it to UTC and defaults to 24 hours before Health began. A naive or invalid instant is a command error.

The cutoff applies to Load age only. It does not replace dependency freshness: a recent load can be Amber when an ancestor is unestablished or newer, and a validation can be Amber after a dependency moves regardless of `as_of`.

## Report and exit behaviour

The report contains Load, Tests and Build sections, subject and outcome counts, non-Green findings and any `dependency_cycle` finding, selected targets, `generated_at`, `as_of`, current Load workflow/timing summary and matching Load activity where available. A finding includes a condition code and may include logical identity, physical target, runtime outcome, workflow, times, failure count and a [detail](#finding-detail).

The Python operation returns `HealthReport`; `is_healthy` is true only for Green. The CLI exits `0` only for Green. Amber, Red and command errors exit `1`. Human output conveys status without requiring terminal colour.

`--json` emits the current report mapping with an explicit `format_version`. The source does not promise that field set, ordering or format-version compatibility remains unchanged; consumers must not infer a broader stability guarantee from the current representation.

### Finding detail

Each finding has a nullable `detail`: the evidence the catalogue already holds about why the finding was raised. It is null when the catalogue records nothing to add. Health adds no catalogue write to produce it. For borrowed objects the Log rows come from the source catalogue, as current Load state does.

| Field | Holds | Read from |
| --- | --- | --- |
| `error` | null, or `type` (the exception class leading the error text, when there is one), `code` (the run's error message code), `message` (the error's first line) and `trace` (the non-blank lines after it, at most 20 lines and 2,048 characters) | The `_.Log` row named by the subject's current `_.LoadStatus` or `_.TestStatus`: its recorded `error_message`, else its `Message`; the code from its recorded messages. Present only when the current status is the subject's own failure. |
| `rule` | null, or `kind`, `description` and `primary_key` of a Test or Assumption | `_.TestDictionary` |
| `counts` | non-zero `failure_count`, `missing_count`, `unexpected_count`, `violation_count` and `rows_rejected` | `_.TestStatus` `Failure count`, overlaid by the counts the `_.Log` row records |
| `caused_by` | `object_id` and `status` of the upstream object whose state left this one without data | Health's own ancestry over current Load state, for blocked loads and validations and for `load_ancestor_unestablished`, including a load a run pruned |
| `messages` | up to 5 recorded warnings and errors, each `severity`, `code` and `message`, for example `dependency_blocked` | the `_.Log` row's recorded messages; errors already given as `error` are left out |
| `truncated` | `true` when the size cap removed something | |

The catalogue records no traceback and no failing rows, so `trace` holds only the lines the run recorded after the error's first line, and a detail never contains sample rows.

Each text in a detail is the text `_.Log` recorded, unchanged: paths, GUIDs and error codes come through as the run wrote them. Anyone who can run Health can already read that table. Each text is capped at 500 characters. A whole detail is capped at 4,096 characters of JSON: Health drops `trace` first, then messages from the last, then shortens the error's first line and the rule's description, and sets `truncated`.

Human output adds one short line under a finding when its detail has something the message does not already say: the error's first line, else the counts, else the first cause, else the first recorded message.

This report follows the [fault-tolerant run](../../estate/recovery/fault-tolerance.md#what-a-run-reports) in which `Exercise.Reading` and `Exercise.DuplicateKey` refused their loads, and two later runs without fault tolerance in which `Exercise.SmallReject` and `Exercise.DuplicateKey` refused their loads. Each Red load carries the error its last run recorded. The two loads pruned beneath `Exercise.Reading` keep their earlier successful loads, so they are Amber and name the failed ancestor. The two readers no load has processed since Build are Amber too. The loads that published with tolerated rejects say how much they left out. The rows that follow, for objects borrowed from the mirrored catalogue, and the Tests and Build sections are omitted:

<!-- cli-capture: {"id": "206-health-detail", "title": "Health · recorded reasons and the failed ancestor"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Health · recorded reasons and the failed ancestor">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Health

  Read catalogue                                                          18.9s
  Read the mirrored catalogue                                             17.6s
  Check installed items                                                    0.1s
  Read installed objects                                                   6.2s
<span class="terminal-status-green">✓ Health                                                                  43.0s</span>

<span class="terminal-status-red">Weaver Health  Red</span>

<span class="terminal-status-red">Load    Red</span>
  Last load activity   0h 7m ago
<span class="terminal-status-red">  3 failed · 2 pending · 2 rejected · 2 skipped · 480 succeeded</span>
<span class="terminal-status-red">  Red    Lakehouse/Landing/Tables/Exercise.Reading</span>
<span class="terminal-status-red">          the last load failed</span>
          20 of 220 rows were rejected, 9.1%, over the 5% reject threshold; the target was not modified
<span class="terminal-status-red">  Red    Warehouse/Operations/Exercise.DuplicateKey</span>
<span class="terminal-status-red">          the last load failed</span>
          10 of 110 rows were rejected; without fault tolerance any reject refuses the load, so the target was not modified
<span class="terminal-status-red">  Red    Warehouse/Operations/Exercise.SmallReject</span>
<span class="terminal-status-red">          the last load failed</span>
          1 of 101 rows were rejected; without fault tolerance any reject refuses the load, so the target was not modified
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Tables/Exercise.ReadingDaily</span>
<span class="terminal-status-red">          the last load of Lakehouse/Landing/Tables/Exercise.Reading failed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Exercise.DailyReadingSummary</span>
<span class="terminal-status-red">          the last load of Lakehouse/Landing/Tables/Exercise.Reading failed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Exercise.DuplicateKeyReader</span>
          no load has processed this object since it was built
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Exercise.WithinGroupReader</span>
          no load has processed this object since it was built
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Files/Exercise.LandingCsv</span>
          the last load completed with rejected rows
          1 of 21 staged files were rejected and left out; the rest were loaded
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Tables/Exercise.ReadingSmall</span>
          the last load completed with rejected rows
          1 of 201 rows were rejected and left out; the rest were loaded
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Tables/Exercise.ReadingDaily</span>
          Lakehouse/Landing/Files/Exercise.LandingCsv has been established since this object was loaded
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Exercise.DailyReadingSummary</span>
          Lakehouse/Landing/Files/Exercise.LandingCsv has been established since this object was loaded
[404 lines omitted]
</code></pre>
</figure>
<!-- /cli-capture -->

In `--json`, the refused load's finding carries the recorded error and its rejected-row count:

```json
{
  "area": "load",
  "code": "load_failed",
  "severity": "red",
  "status": "failed",
  "message": "the last load failed",
  "object_id": "Lakehouse/Landing/Tables/Exercise.Reading",
  "target": "Lakehouse/Landing",
  "workflow_id": "[workflow-id]",
  "started_at": "2026-12-03T14:14:12.671694+00:00",
  "completed_at": "2026-12-03T14:14:43.901313+00:00",
  "failure_count": null,
  "detail": {
    "error": {
      "type": null,
      "code": "primitive_failure",
      "message": "20 of 220 rows were rejected, 9.1%, over the 5% reject threshold; the target was not modified",
      "trace": null
    },
    "rule": null,
    "counts": {
      "rows_rejected": 20
    },
    "caused_by": [],
    "messages": [],
    "truncated": false
  }
}
```

and the first load pruned beneath it names it in `caused_by`:

```json
{
  "area": "load",
  "code": "load_ancestor_unestablished",
  "severity": "amber",
  "status": "succeeded",
  "message": "the last load of Lakehouse/Landing/Tables/Exercise.Reading failed",
  "object_id": "Lakehouse/Landing/Tables/Exercise.ReadingDaily",
  "target": "Lakehouse/Landing",
  "workflow_id": "[workflow-id]",
  "started_at": "2026-12-03T13:12:35.183411+00:00",
  "completed_at": "2026-12-03T13:12:48.387276+00:00",
  "failure_count": null,
  "detail": {
    "error": null,
    "rule": null,
    "counts": {},
    "caused_by": [
      {
        "object_id": "Lakehouse/Landing/Tables/Exercise.Reading",
        "status": "failed"
      }
    ],
    "messages": [],
    "truncated": false
  }
}
```

Health never writes current state or history. It reports partial state left by other operations; rerunning Health only rereads that state and does not repair, retry or roll it back.

## Remote mirrored catalogues

### Limitation and workaround

To assess borrowed objects, run Health using the mirror's own workspace configuration with its `mirror:` source set. Joined Health currently leaves a remote mirrored catalogue unassessed, even when its production catalogue is also supplied. Use the mirror's own configuration for that assessment; the joined report identifies the incomplete scope.

## Several catalogues

Repeating `--catalogue` (Python `catalogue=[...]`) with more than one value reads those catalogues together. Each value is `Workspace/Warehouse/Name`; `Warehouse/Name` is in the working workspace. The working workspace resolves by the ordinary precedence and, when nothing names one, is the first catalogue's workspace. Giving one catalogue twice is a command error. Health needs read access to every catalogue given; see [Permissions](../permissions.md).

**Join.** Each physical Shortcut a catalogue records is matched to the given catalogue whose installation binds the Fabric item it names, by workspace, kind and item name; the Shortcut's path gives the producer object, which becomes an ancestor of the Shortcut's readers. A Shortcut whose target no given catalogue installs, or more than one installs, joins nothing. Nothing else is declared. A cycle is between objects: two catalogues that read different objects of each other's form none.

**Labels.** Each catalogue is labelled by its workspace name, or `Workspace/Name` when two catalogues given share a workspace. A finding names an object in another catalogue as `Label: identity`.

**Selection.** Repeatable `--item` accepts:

| Form | Selects |
| --- | --- |
| `Kind/Name` | an item of the working workspace's catalogue |
| `Workspace/Kind/Name` | an item of that workspace's catalogue |
| `Workspace` | every item of that workspace's catalogue |
| `Workspace/Warehouse/Catalogue/Kind/Name` | an item, where one workspace holds two catalogues given |

Without `--item`, every catalogue is reported with its whole installed estate. With `--item`, only catalogues with a named item, and any catalogue that could not be read, are reported; the others are read for their graph and load state and are not inventoried.

**Assessment.** Each reported catalogue is assessed as one catalogue is, with managed ancestry through the others: a foreign ancestor that failed, has not processed, or was established after the reader makes the reader Amber. A Load run records nothing for a load it [pruned](load.md#fault-tolerance) beneath a failure, so that load keeps its last real outcome. Health reads the pruned chain from ancestry: each load beneath the failed one is Amber `load_ancestor_unestablished`, and its `detail.caused_by` names the failed ancestor. A load that ran on a failed load's last published state reads the same way.

Load times are not compared between members of a cycle, whichever catalogues hold them. A mirrored catalogue's load state comes from its configured source. See [remote mirrored catalogues](#remote-mirrored-catalogues) for the working-configuration requirement.

**Failures.** A catalogue that cannot be read, interpreted or assessed, or whose selected targets cannot be inventoried, keeps its place with the error and no report. It counts as Amber. An object that reads into a catalogue that could not be read, or whose load state could not be interpreted, has an Amber `load_ancestor_unobserved` finding: whether it is current is unverified. These are not command errors.

**Report.** The Python operation returns `JoinedHealthReport`. Its status is the worst catalogue's status; `is_healthy` and CLI exit `0` require Green. Human output gives each catalogue's report under its label and reference, in the order given, then **Cycles across catalogues**. `--json` emits `format_version` `1`, `generated_at`, `as_of`, `status`, `complete` (every catalogue was assessed), `catalogues` (each with `label`, `catalogue`, `status`, `report` and `error`) and `cycles`. A cycle within one catalogue is that catalogue's `dependency_cycle` finding; `cycles` lists each cycle whose members span catalogues, once, by qualified node.

See [`weaver health`](../cli/health.md), [Load](load.md), [Test](test.md), [State and Health](../../estate/catalogue-and-health/state-and-health.md), and [Catalogue schema](../catalogue-schema.md).
