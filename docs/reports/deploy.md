# Deploy a native Report

A native Report's local association identifies the model it belongs to, not the service IDs it will have in a workspace. Build deploys the linked model first, then binds the Report to that deployed model without rewriting the local `definition.pbir`.

## Start with the linked pair

The [native Parcel model task](../semantic-models/native-tmdl.md) provides the working model and overlays for this example; Initialise has already written its linked Report. If you are starting here, [install Weaver](../getting-started/installation.md) and generate the pair:

```bash
weaver initialise \
  --workspace "Parcel Development" \
  --project-folder ./parcel \
  --semantic-model Parcel \
  --example Parcel
cd parcel
```

Open `PowerBI/Parcel/Parcel.pbip` in Desktop to inspect the Report. Its association is authored in `PowerBI/Parcel/Parcel.Report/definition.pbir`:

<!-- initialise:PowerBI/Parcel/Parcel.Report/definition.pbir -->
```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/fabric/item/report/definitionProperties/2.0.0/schema.json",
  "version": "4.0",
  "datasetReference": {
    "byPath": {
      "path": "../Parcel.SemanticModel"
    }
  }
}
```
<!-- /initialise -->

The path is relative to the `.Report` directory. This file supplies the model association, while the rest of the native Report payload supplies the pages and visuals. The example includes both its page and card definitions; `definition.pbir` alone is not a complete Report. [Native project layout](../reference/power-bi/project-layout.md#report-discovery-and-association) describes discovery for your own project.

This starts in [Power BI-only mode, without a Catalogue](../semantic-models/index.md#power-bi-only-without-a-catalogue), in an existing Power BI service workspace with suitable licensing and the permissions described below. Native-only Initialise writes the linked pair, workspace configuration and supporting local project files; it creates no Catalogue Warehouse or Fabric Environment by default. This inline model and Report need no Lakehouse, Warehouse workload or Spark runtime.

## Choose the destination and Build

The generated `workspace-config.yml` already binds `SemanticModel/Parcel` and `Report/Parcel` to their physical items in Parcel Development. Any Lakehouse or Warehouse bindings in that file remain unchanged; this Build selects only the linked pair.

Build creates missing selected models and Reports or updates existing ones, so pick item names that do not collide with anything else in the workspace. Your account needs permission to create, update and read back both items, and the workspace licence and capacity must support the model's storage mode. See [Service requirements](../reference/power-bi/requirements-and-compatibility.md#runtime-and-service-access) for the full requirements.

Run from the example directory:

```bash
weaver check
weaver build --item SemanticModel/Parcel --item Report/Parcel
```

<!-- cli-capture: {"id": "85-native-annotation-and-report-build", "title": "Build · deploy and verify the linked pair"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · deploy and verify the linked pair">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  none
Targets
  SemanticModel/Parcel
  Report/Parcel


Build

    Create Report/Parcel                                                                                  20.5s
  Create Power BI items                                                                                   20.5s
  Resolve semantic data sources                                                                            0.0s
    Resolve SemanticModel/Parcel                                                                           0.0s
    Resolve Report/Parcel                                                                                  0.0s
  Read target inventories                                                                                  0.1s
  Read semantic sources                                                                                    0.0s
  Prepare bundle                                                                                           0.0s

Install selection
  SemanticModel/Parcel
    changed                 1
    selected for build      1
  Report/Parcel
    changed                 1
    selected for build      1

→   SemanticModel/Parcel · Deploy semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel · Deploy semantic definitions · 1 action                                         20.9s</span>
→   SemanticModel/Parcel, Report/Parcel · Verify deployed semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel, Report/Parcel · Verify deployed semantic definitions · 1 action                 20.3s</span>
→   Report/Parcel · Deploy Report definitions · 1 action
<span class="terminal-status-green">✓   Report/Parcel · Deploy Report definitions · 1 action                                                  20.2s</span>
→   Report/Parcel · Verify deployed Report definitions · 1 action
<span class="terminal-status-green">✓   Report/Parcel · Verify deployed Report definitions · 1 action                                         20.9s</span>
  Install                                                                                                 1m22s
<span class="terminal-status-green">✓ Build                                                                                                   1m42s</span>

Installation
<span class="terminal-status-green">    4 succeeded</span>
    0 failed
    0 skipped
  Report  [local-path]
  Bundle  77fae85b9e4dde1c2e0adcae6ffb1bc0fad73c25cc5355dc3a93dbe217516b8f
</code></pre>
</figure>
<!-- /cli-capture -->

`weaver check` validates your local files without contacting Fabric. These two selectors deploy only the inline model and its Report, not the source-backed models. Build deploys and verifies `Parcel` first, then deploys the Parcel Report and checks its model binding. The deployed payload uses the service's workspace and model IDs while your local `byPath` and PBIR files stay untouched.

Without a catalogue, a linked Report must include its local model in the same Build. In a catalogue-backed project, a Report-only Build can use an already certified installed model whose recorded binding matches the resolved destination and source requirements. See [Report binding](../reference/power-bi/requirements-and-compatibility.md#report-binding) before selecting only `Report/Parcel`.

## Inspect the Report

In the service workspace, find the Parcel Report and check that its linked model is `Parcel` in **Parcel Development**. Open the workspace’s **lineage view** and follow the Report’s model link. Confirm it points to the Parcel semantic model in this workspace, not a similarly named model in another destination.

To view the generated Report’s card after loading its inline data, refresh the **model** with an identity allowed to refresh it:

```bash
weaver load SemanticModel/Parcel
```

With permission to view the Report and query its model, open the card: it shows **Delivery Count 2**. Reports have no separate Load, Test or refresh operation; data refresh and validation belong to the model.

The deployed Report now points to the development workspace's model while its source file still points to `../Parcel.SemanticModel`. Next, see [Development and production Reports](environments.md) to deploy the same Report to a second workspace with a different configuration file.
