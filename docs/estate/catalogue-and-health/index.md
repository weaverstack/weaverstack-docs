# Catalogue and Health

The last command's result is only part of an estate's current state. A Table may have loaded successfully while its validations are now stale, or a model may still need a refresh after its source changed. The catalogue keeps installed definitions and operation results together. Health uses those records and dependencies to explain which work needs attention.

The example uses the installed [mapped Landing/Operations project](../environments/index.md#bind-the-project-to-fabric) and its `workspace-development.yml`. Health can inspect that state without another Load or Test:

```bash
weaver health --workspace-config workspace-development.yml
```

Models and Reports added through [the estate mapping](../environments/index.md#a-model-and-report-variation) use that same configuration; their installed model-refresh and validation results appear in this Health report. Another working project can be inspected with its own configuration, without returning to the Warehouse starter.

Without an item selector, Health covers the whole managed installed estate. It reads recorded state and, by default, compares installed claims with physical inventory. It does not read unbuilt source, load data or execute validations.

If this Catalogue already contains other projects, their findings are included too. To inspect only the continuing Parcel items:

```bash
weaver health --item Lakehouse/Landing --item Warehouse/Operations --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "56-scoped-estate-health", "title": "Health · the two Parcel items after Test"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Health · the two Parcel items after Test">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Health

  Read catalogue                                                                                           2.6s
  Check installed items                                                                                    0.1s
  Read installed objects                                                                                   3.0s
<span class="terminal-status-green">✓ Health                                                                                                   5.8s</span>

<span class="terminal-status-green">Weaver Health  Green</span>

<span class="terminal-status-green">Load    Green</span>
  Last load activity   0h 3m ago
<span class="terminal-status-green">  8 succeeded</span>

<span class="terminal-status-green">Tests   Green</span>
<span class="terminal-status-green">  4 succeeded</span>

<span class="terminal-status-green">Build   Green</span>
  Installed estate consistent (29 objects)

Slowest loads
  Lakehouse/Landing/Tables/Parcel.Event          12.8s
  Lakehouse/Landing/Tables/Parcel.CurrentStatus  7.6s
  Warehouse/Operations/Parcel.StatusEvent        5.0s
  Warehouse/Operations/Parcel.LiveStatus         5.0s
  Lakehouse/Landing/Files/Parcel.StatusFiles     2.9s

Largest changes
  Warehouse/Operations/Parcel.LakehouseCurrentStatus  read 2  +2 ~0 -0 !0
</code></pre>
</figure>
<!-- /cli-capture -->


## Find the work that needs attention

Health separates three questions:

| Section | What to look for | Usual next action |
| --- | --- | --- |
| Load | Installed Tables/Folders or registered model refreshes that are pending, stale, rejected, failed or blocked | Correct the condition, then Load the intended work |
| Tests | Installed Tests and Assumptions that have not passed against their current inputs | Correct data or validation, then Test again |
| Build | Installed claims that are inconsistent or absent in the inspected physical form | Inspect bindings and installation, then reconcile with Build |

Green means the assessed subjects have no current finding. Amber identifies work that needs attention without a current failure, such as an unrun Table, rejected input or stale Test. Red identifies a recorded failure or inconsistent installation. The overall colour is the worst section colour; act on its named findings, not on colour alone.

Objects that read one another form a dependency cycle. Health names the members in a Green Build finding and does not compare their load times; see [Cycles](../across-catalogues.md#cycles).

For example, after loading the connected Parcel items but before rerunning Test, the report retained four successful historical validations and marked them stale:

```bash
weaver health --item Lakehouse/Landing --item Warehouse/Operations
```

<!-- cli-capture: {"id": "53-cross-item-health", "title": "Health · successful validations with newer inputs"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Health · successful validations with newer inputs">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Health

  Read catalogue                                                                                           2.8s
  Check installed items                                                                                    0.2s
  Read installed objects                                                                                   3.2s
<span class="terminal-status-green">✓ Health                                                                                                   6.1s</span>

<span class="terminal-status-amber">Weaver Health  Amber</span>

<span class="terminal-status-green">Load    Green</span>
  Last load activity   0h 0m ago
<span class="terminal-status-green">  8 succeeded</span>

<span class="terminal-status-amber">Tests   Amber</span>
<span class="terminal-status-green">  4 succeeded</span>
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Parcel.CurrentStatusMatches</span>
<span class="terminal-status-green">          Lakehouse/Landing/Files/Parcel.Events has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Lakehouse/Landing/Parcel.EventStatusIsKnown</span>
<span class="terminal-status-green">          Lakehouse/Landing/Files/Parcel.Events has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Parcel.CurrentStatusMatches</span>
<span class="terminal-status-green">          Warehouse/Operations/Parcel.StatusEvent has been loaded since this validation passed</span>
<span class="terminal-status-amber">  Amber  Warehouse/Operations/Parcel.StatusIsKnown</span>
<span class="terminal-status-green">          Warehouse/Operations/Parcel.StatusEvent has been loaded since this validation passed</span>

<span class="terminal-status-green">Build   Green</span>
  Installed estate consistent (29 objects)

Slowest loads
  Lakehouse/Landing/Tables/Parcel.Event          12.8s
  Lakehouse/Landing/Tables/Parcel.CurrentStatus  7.6s
  Warehouse/Operations/Parcel.StatusEvent        5.0s
  Warehouse/Operations/Parcel.LiveStatus         5.0s
  Lakehouse/Landing/Files/Parcel.StatusFiles     2.9s

Largest changes
  Warehouse/Operations/Parcel.LakehouseCurrentStatus  read 2  +2 ~0 -0 !0
</code></pre>
</figure>
<!-- /cli-capture -->

<details markdown="1">
<summary>A failed validation is different from a stale one</summary>

The [Warehouse failure exercise](../../warehouse/tests.md#optional-make-one-discrepancy-visible) installs an intentionally wrong expected status, then runs Test. Its recorded finding is Red, not Amber:

```bash
weaver health --item Warehouse/Operations
```

<!-- cli-capture: {"id": "20-health-failed-test", "title": "Health · deliberate Warehouse finding"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Health · deliberate Warehouse finding">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Health

  Read catalogue                                                                                           2.6s
  Check installed items                                                                                    0.1s
  Read installed objects                                                                                   0.7s
<span class="terminal-status-green">✓ Health                                                                                                   3.4s</span>

<span class="terminal-status-red">Weaver Health  Red</span>

<span class="terminal-status-green">Load    Green</span>
  Last load activity   0h 1m ago
<span class="terminal-status-green">  1 succeeded</span>

<span class="terminal-status-red">Tests   Red</span>
<span class="terminal-status-red">  1 failed · 1 succeeded</span>
<span class="terminal-status-red">  Red    Warehouse/Operations/Parcel.CurrentStatusMatches</span>
<span class="terminal-status-red">          the last run failed</span>

<span class="terminal-status-green">Build   Green</span>
  Installed estate consistent (10 objects)

Slowest loads
  Warehouse/Operations/Parcel.StatusEvent     4.9s

Largest changes
  Warehouse/Operations/Parcel.StatusEvent     read 3  +3 ~0 -0 !0
</code></pre>
</figure>
<!-- /cli-capture -->

Restoring the expected SQL and rerunning Test returned that item to Green.

</details>

A model refresh becomes stale if its upstream source loads afterwards, and a passing DAX Test becomes stale when the model changes. Reports have installation and binding status in Health, with no data refresh, Test or visual rendering check.

Age and dependency freshness are tracked separately. `load --stale` selects objects whose Load health is not Green without reloading Green upstreams. See [Health behaviour](../../reference/operation-behaviour/health.md) for the optional `--as-of` freshness cutoff, and [State and Health](state-and-health.md) for how stale, failed and Build states are assessed.

## Follow a finding into the catalogue

The catalogue Warehouse stores its operational tables under the `_` schema:

| Question | Inspect |
| --- | --- |
| Which physical targets hold the installed logical items? | `_.Installation` |
| Which objects did Build certify, and what did it declare? | `_.Registry`, the schema/Table/Folder/column/key dictionaries, `_.Dependency` and `_.Shortcut` |
| What model source, measure, relationship or DAX validation was installed? | `_.SemanticModel`, its Table/Column/Measure/Relationship records and `_.SemanticModelTest` |
| What is the current Load or validation outcome? | `_.LoadStatus`, `_.TestStatus` |
| Where does the next incremental read begin? | `_.Bookmark`, the consuming object’s latest clean processing boundary |
| What happened during earlier work? | `_.Log` and `_.LoadStatistic`, correlated with the operation’s workflow identifier |
| Which objects still borrow source-owned data after Mirror? | `_.Mirror`, when borrowed state exists |

Query the catalogue's SQL endpoint read-only when you want more detail than the Health summary shows:

```sql
select * from [_].[Installation];
select * from [_].[LoadStatus];
select * from [_].[TestStatus];
```

Interpret current status separately from history. A load pruned beneath a failure records nothing: its current status stays its last real outcome, with no new Log row or load statistic. `Blocked` rows can still appear in catalogues written by earlier versions of Weaver. Build establishes fresh current state for changed installed objects; earlier history remains. Do not edit catalogue rows by hand: use the operations that reconcile definitions, bindings and results together.

To browse the same state in Power BI, deploy the [Catalogue Dashboard](../catalogue-dashboard.md).

See [Reading the catalogue](../../reference/catalogue-tour.md) for a guided tour of the tables, the [Catalogue schema reference](../../reference/catalogue-schema.md) for exact columns and values, and [Row auditing and operational history](row-auditing.md) for row timestamps and history retention. (The catalogue records managed lineage, not external connections outside Weaver.)

By default, Health reads your configured catalogue. When your estate reads data from another team's catalogue, pass `--catalogue` more than once to assess them together — see [Work across teams' catalogues](../across-catalogues.md).

Catalogue-free Power BI runs and file-mode Tests return their reports directly without writing to a catalogue, so they do not appear in Health. In a mirrored development estate, borrowed objects take their Load state from the source catalogue while local objects use the destination catalogue.

From here, see [The development cycle](../development-cycle.md) for making source edits, or [Recover failed work](../recovery/index.md) if Health reported a failure.
