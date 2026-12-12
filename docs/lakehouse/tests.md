# Testing Lakehouse data

A completed Load tells you the pipeline ran, but not whether it chose the right latest event or accepted an unknown status. The generated validations check both questions: a Test compares CurrentStatus with expected parcels, and an Assumption finds events with unrecognised statuses. Build installs these validations beside the same Folder and Tables; Test runs them separately from Load.

The example uses the same `parcel` project with Event and CurrentStatus loaded. The [Python project](python.md) provides these Tables and their generated validations.

## Compare CurrentStatus with an independent result

Open the generated `Lakehouse/Landing/tests/Parcel.CurrentStatusMatches.sql`:

<!-- initialise:Lakehouse/Landing/tests/Parcel.CurrentStatusMatches.sql -->
```sql
/*
Test ID: Parcel.CurrentStatusMatches

Description: Current statuses match the carrier export's expected latest events.

Primary key: Parcel ID
*/
select *
from values
    ('P-1001', 'In transit', 'Central'),
    ('P-1002', 'Delivered', 'South')
as expected(`Parcel ID`, `Status`, `Depot`);

select `Parcel ID`, `Status`, `Depot`
from Parcel.CurrentStatus;
```
<!-- /initialise -->

The first query is the expected result from the small carrier export; the second reads the installed Table. It does not repeat CurrentStatus's window calculation. Both return `Parcel ID`, `Status` and `Depot` in the same order. `Primary key` pairs diagnostic rows for a parcel without changing what is compared; both queries must return it, and it must uniquely identify each row on both sides or the Test errors.

## Find unknown event statuses

Open the generated `Lakehouse/Landing/assumptions/Parcel.EventStatusIsKnown.sql`:

<!-- initialise:Lakehouse/Landing/assumptions/Parcel.EventStatusIsKnown.sql -->
```sql
/*
Assumption ID: Parcel.EventStatusIsKnown

Description: Every parcel event has a recognised status.
*/
select `Parcel ID`, `Event sequence`, `Status`
from Parcel.Event
where `Status` is null
   or `Status` not in ('Accepted', 'In transit', 'Delivered');
```
<!-- /initialise -->

An Assumption returns the rows that contradict its statement. This one passes only when that query returns no rows. SQL validations infer their managed dependencies from relation references; unlike Spark SQL Tables, they do not require an explicit `Dependencies` field.

## Run both validations

Initialise wrote both validations and the first Build installed them, so run them directly:

```bash
weaver test Lakehouse/Landing
```

<!-- cli-capture: {"id": "47-lakehouse-test", "title": "Test · independent expected rows and known statuses"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Test · independent expected rows and known statuses">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Test

  Read catalogue                                                                                           3.8s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  38.5s
→   Test Lakehouse/Landing/Parcel.CurrentStatusMatches
→   Test Lakehouse/Landing/Parcel.EventStatusIsKnown
<span class="terminal-status-green">✓   Test Lakehouse/Landing/Parcel.EventStatusIsKnown                                                      11.7s</span>
<span class="terminal-status-green">✓   Test Lakehouse/Landing/Parcel.CurrentStatusMatches                                                    14.4s</span>
  Execute                                                                                                 12.6s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Test                                                                                                    1m05s</span>

<span class="terminal-status-green">test passed</span>

Test summary
<span class="terminal-status-green">    2 passed</span>
    0 failed
  Workflow: aad398f828a7466fa86ed6f57fb89d1e
</code></pre>
</figure>
<!-- /cli-capture -->

```bash
weaver health --item Lakehouse/Landing
```

Both validations passed against the original export. Build installs validations but does not run them, and Test does not load their inputs for you. When you add or edit a validation, Check and Build install it before Test.

To run these source files before installing a validation edit:

```bash
weaver test Lakehouse/Landing \
  --file Lakehouse/Landing/tests/Parcel.CurrentStatusMatches.sql \
  --file Lakehouse/Landing/assumptions/Parcel.EventStatusIsKnown.sql
```

File mode reads the deployed Tables but records no catalogue Test state. The installed-mode command above records its result for Health; file mode returns the result separately while you work on the source.

## Optional: diagnose one mismatch

In the Test's expected query only, change P-1001's status from `In transit` to `Delivered`. Leave the Folder, Event and CurrentStatus unchanged. Check and Build the validation edit, then select that installed Test. `--name` takes the Test's name:

```bash
weaver check
weaver build --item Lakehouse/Landing
weaver test Lakehouse/Landing --name Parcel.CurrentStatusMatches
weaver health --item Lakehouse/Landing
```

The selected Test should fail and return diagnostic rows showing the expected `Delivered` and actual `In transit`. Health should show the failed validation. There is no Load here because the data declarations and their intended data have not changed. Restore the expected value, Check and Build again, then rerun the selected Test; it should succeed.

With a fixed CSV export, it is easy to write out the exact expected rows. Once the source changes over time, you also need bookmarks to track what has been processed: [Incremental load via bookmarks](incremental.md) adds a changing carrier feed and `LiveStatus` Table to this project.

For the full comparison, diagnostic and recording rules, see [Tests](../reference/weaver-documents/test.md), [Assumptions](../reference/weaver-documents/assumption.md) and [Test behaviour](../reference/operation-behaviour/test.md). Python validations follow the same model: a `Test` implements `expected()` and `actual()` returning Spark DataFrames, and an `Assumption` implements `read()` returning failing rows.
