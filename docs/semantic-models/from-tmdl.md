# Author a model from TMDL

A standalone named TMDL file can supply a model without a native `.SemanticModel` directory. A small hand-authored model can hold its complete definition in that file rather than a directory tree. Existing PBIP projects do not need to convert.

## 1. Write one complete model

The [generated Parcel project](native-tmdl.md) supplies the workspace configuration for this example. ParcelSummary is an additional model; the existing native model and Report stay in place. Create `PowerBI/Parcel/ParcelSummary.tmdl`:

```tmdl
model Model
    culture: en-US
    defaultMode: import

table Delivery
    measure 'Delivery Count' = SUM(Delivery[Delivered])
        formatString: 0
    measure InternalCost = 7
        formatString: 0.00
    column Delivered
        dataType: int64
        sourceColumn: Delivered
        summarizeBy: sum
    partition Delivery = m
        mode: import
        source =
            let
                Source = #table(type table [Delivered = Int64.Type], {{1}, {1}, {0}})
            in
                Source
```

The filename declares `SemanticModel/ParcelSummary`. There is no Report in this example. If a same-name native `ParcelSummary.SemanticModel` exists, this file instead overlays it: the two sources contribute to one model rather than declaring independent definitions.

Add this binding under `targets` in the existing `workspace-config.yml`, keeping all existing entries:

```yaml title="Add under targets"
  SemanticModel/ParcelSummary: ParcelSummary
```

The [ordinary service licensing and permissions](native-tmdl.md) apply. The inline Import partition needs no managed source, catalogue or Fabric Environment.

## 2. Deploy and refresh

```bash
weaver check
weaver build --item SemanticModel/ParcelSummary
weaver load SemanticModel/ParcelSummary
```

<!-- cli-capture: {"id": "95a-summary-build", "title": "Build · a model authored as one TMDL file"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · a model authored as one TMDL file">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  none
Targets
  SemanticModel/ParcelSummary


Build

    Create SemanticModel/ParcelSummary                                                                    20.4s
  Create Power BI items                                                                                   20.4s
  Resolve semantic data sources                                                                            0.0s
    Resolve SemanticModel/ParcelSummary                                                                    0.0s
  Read target inventories                                                                                  0.1s
  Read semantic sources                                                                                    0.0s
  Prepare bundle                                                                                           0.0s

Install selection
  SemanticModel/ParcelSummary
    changed                 1
    selected for build      1

→   SemanticModel/ParcelSummary · Deploy semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/ParcelSummary · Deploy semantic definitions · 1 action                                  21.1s</span>
→   SemanticModel/ParcelSummary · Verify deployed semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/ParcelSummary · Verify deployed semantic definitions · 1 action                         20.3s</span>
  Install                                                                                                 41.4s
<span class="terminal-status-green">✓ Build                                                                                                   1m01s</span>

Installation
<span class="terminal-status-green">    2 succeeded</span>
    0 failed
    0 skipped
  Report  [local-path]
  Bundle  022c8b5f73ad231fe046a302857095a1290b36e5ed37a599e7f8c2bf41cf1694
</code></pre>
</figure>
<!-- /cli-capture -->

After refresh, the Delivery table has three rows and Delivery Count is 2. `weaver check` validates the local TMDL syntax and project layout; it does not evaluate M queries or check service permissions.

If the project has a [shared policy](shared-policy.md), it applies here too: ParcelSummary picks up the Display calculation group. Because the standalone file acts as the model's own layer, its `formatString: 0` overrides the policy's `#,##0`, just like a same-name overlay.

## 3. Generate a table from a managed source { #3-generate-from-a-managed-source-only-when-needed }

A table without its own partition can take its columns and partition from a managed Lakehouse or Warehouse source. The source Lakehouse or Warehouse must already be built (and loaded if you want data), and you need the permissions and connections the model's storage mode requires. Without a catalogue, the source item must also be a configured target.

This example uses the Warehouse source from [Managed sources](managed-sources.md) (complete that page first if you are starting here) and defines a separate model so `ParcelSummary` stays untouched. Create `PowerBI/Parcel/ParcelSourceSummary.tmdl`:

```tmdl
model Model
    defaultMode: import
    annotation 'Weaver.BaseSemanticModels' = Parcel

table CurrentStatus
    annotation 'Weaver.Source' = Warehouse/Operations/Parcel.CurrentStatus
    measure 'Managed Parcel Count' = COUNTROWS(CurrentStatus)
```

Add `SemanticModel/ParcelSourceSummary: ParcelSourceSummary` under `targets`, then build and refresh just the new model:

```bash
weaver check
weaver build --item SemanticModel/ParcelSourceSummary --bind-data-sources
weaver load SemanticModel/ParcelSourceSummary
```

The deployed `CurrentStatus` table now has columns and an Import partition generated from the managed Warehouse source. `Managed Parcel Count` evaluates to 2 after the source loads and the model refreshes. Refresh uses an existing connection in Fabric; Weaver does not create credentials.

With `defaultMode: import`, Weaver generates an M navigation partition. Otherwise it generates a Direct Lake entity partition, which requires the usual Direct Lake source, service and capacity setup. Audit and signature housekeeping columns from the source are skipped unless you declare them yourself, native descriptions take precedence over source metadata, and unsupported source column types fail the build.

If a table already has an authored partition, Weaver keeps that partition and its column types — adding `Weaver.Source` then supplies lineage and metadata rather than generating a replacement query or columns. See [Connect a managed Fabric source](managed-sources.md) for an example of that pattern.

Build deploys the compiled definition to Fabric without modifying your TMDL files on disk.

## Related tasks

- [Look up source generation and annotation boundaries](../reference/power-bi/annotations.md#weaversource).
- [Reuse models through composition](composition.md).
- [Look up native layout](../reference/power-bi/project-layout.md).
