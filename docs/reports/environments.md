# Development and production Reports

Development and production copies of a Report use the same project files with different workspace configurations. Changing the configuration switches the physical model and Report names and updates the Report's deployed model binding without editing its PBIR files.

This page builds on the linked model and Report from [Deploy a native Report](deploy.md) (follow that page first if you are starting here). The two configurations below deploy that same pair to separate workspaces.

## Select the two destinations

The configurations below are for a standalone Power BI project in two disposable workspaces, with no Lakehouse or Warehouse. If your project also manages Fabric data items, copy your existing working configuration and update its workspace, catalogue, runtime and target names instead.

Create `workspace-development.yml` and `workspace-production.yml` as shown below (or add the two `targets` entries if you already have these files from the [estate pages](../estate/environments/index.md)). Use disposable workspaces for both — the `Production` name here is just a second test workspace.

```yaml title="workspace-development.yml"
workspace: Parcel Development
targets:
  SemanticModel/Parcel: Parcel_Dev
  Report/Parcel: Parcel_Report_Dev
```

```yaml title="workspace-production.yml"
workspace: Parcel Production
targets:
  SemanticModel/Parcel: Parcel_Production
  Report/Parcel: Parcel_Report_Production
```

`SemanticModel/Parcel` and `Report/Parcel` stay the same logical names in both files, and the Report's `definition.pbir` keeps its [`byPath`](deploy.md#start-with-the-linked-pair) link to `../Parcel.SemanticModel`.

## Build and check each binding

Your account needs permission to create, update and read back models and Reports in both workspaces. Because Build updates existing items with matching names, pick item names that do not collide with anything else in those workspaces.

```bash
weaver check
weaver build --item SemanticModel/Parcel --item Report/Parcel --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "100-report-development-build", "title": "Build · development pair and binding"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · development pair and binding">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  none
Targets
  SemanticModel/Parcel → SemanticModel/Parcel_Dev
  Report/Parcel → Report/Parcel_Report_Dev


Build

    Create SemanticModel/Parcel_Dev                                                                       20.4s
    Create Report/Parcel_Report_Dev                                                                       20.4s
  Create Power BI items                                                                                   40.8s
  Resolve semantic data sources                                                                            0.0s
    Resolve SemanticModel/Parcel_Dev                                                                       0.0s
    Resolve Report/Parcel_Report_Dev                                                                       0.0s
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

→   SemanticModel/Parcel_Dev · Deploy semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel_Dev · Deploy semantic definitions · 1 action                                     20.8s</span>
→   SemanticModel/Parcel_Dev, Report/Parcel_Report_Dev · Verify deployed semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel_Dev, Report/Parcel_Report_Dev · Verify deployed semantic definitions · 1 action   20.3s</span>
→   Report/Parcel_Report_Dev · Deploy Report definitions · 1 action
<span class="terminal-status-green">✓   Report/Parcel_Report_Dev · Deploy Report definitions · 1 action                                       20.2s</span>
→   Report/Parcel_Report_Dev · Verify deployed Report definitions · 1 action
<span class="terminal-status-green">✓   Report/Parcel_Report_Dev · Verify deployed Report definitions · 1 action                              20.9s</span>
  Install                                                                                                 1m22s
<span class="terminal-status-green">✓ Build                                                                                                   2m03s</span>

Installation
<span class="terminal-status-green">    4 succeeded</span>
    0 failed
    0 skipped
  Report  [local-path]
  Bundle  f7345cfe19259f1f928996d8706d49675513a3b458671153b890f823bb739284
</code></pre>
</figure>
<!-- /cli-capture -->

```bash
weaver build --item SemanticModel/Parcel --item Report/Parcel --workspace-config workspace-production.yml
```

<!-- cli-capture: {"id": "101-report-production-build", "title": "Build · production pair in its own workspace"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · production pair in its own workspace">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Production
Catalogue  none
Targets
  SemanticModel/Parcel → SemanticModel/Parcel_Production
  Report/Parcel → Report/Parcel_Report_Production


Build

    Create SemanticModel/Parcel_Production                                                                20.7s
    Create Report/Parcel_Report_Production                                                                20.5s
  Create Power BI items                                                                                   41.2s
  Resolve semantic data sources                                                                            0.0s
    Resolve SemanticModel/Parcel_Production                                                                0.0s
    Resolve Report/Parcel_Report_Production                                                                0.0s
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

→   SemanticModel/Parcel_Production · Deploy semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel_Production · Deploy semantic definitions · 1 action                              20.9s</span>
→   SemanticModel/Parcel_Production, Report/Parcel_Report_Production · Verify deployed semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel_Production, Report/Parcel_Report_Production · Verify deployed semantic definitions · 1 action   20.3s</span>
→   Report/Parcel_Report_Production · Deploy Report definitions · 1 action
<span class="terminal-status-green">✓   Report/Parcel_Report_Production · Deploy Report definitions · 1 action                                20.2s</span>
→   Report/Parcel_Report_Production · Verify deployed Report definitions · 1 action
<span class="terminal-status-green">✓   Report/Parcel_Report_Production · Verify deployed Report definitions · 1 action                       20.7s</span>
  Install                                                                                                 1m22s
<span class="terminal-status-green">✓ Build                                                                                                   2m03s</span>

Installation
<span class="terminal-status-green">    4 succeeded</span>
    0 failed
    0 skipped
  Report  [local-path]
  Bundle  403cd167767b9cc2ac283af36facf58c592fbba6ff91625287718bad2ad07fc1
</code></pre>
</figure>
<!-- /cli-capture -->

Each Build ran in its own workspace and selected the linked model with the Report, as a catalogue-free project requires. If the development pair is already deployed, only the production Build is new work.

The expected service bindings are below. Both the workspace and model name matter: a matching display name alone would not establish that a Report points to the intended destination.

| Configuration | Workspace | Report | Linked semantic model |
| --- | --- | --- | --- |
| `workspace-development.yml` | Parcel Development | `Parcel_Report_Dev` | `Parcel_Dev` |
| `workspace-production.yml` | Parcel Production | `Parcel_Report_Production` | `Parcel_Production` |

In each workspace’s **lineage view**, follow the deployed Report’s semantic-model link. Confirm both its name and workspace against the table above. The production Report must link to `Parcel_Production`, not to the development model. The source `byPath` remains unchanged.

For a viewing check, refresh each model with refresh permission, then open each Report with view/query permission:

```bash
weaver load SemanticModel/Parcel --workspace-config workspace-development.yml
weaver load SemanticModel/Parcel --workspace-config workspace-production.yml
```

<!-- cli-capture: {"id": "103-report-production-refresh", "title": "Load · refresh the production model"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · refresh the production model">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Resolve semantic models                                                                                  0.4s
  Read catalogue                                                                                           0.0s

Workspace  Parcel Production
Catalogue  none
Targets
  SemanticModel/Parcel → SemanticModel/Parcel_Production

  Build run graph                                                                                          0.0s
→   Load SemanticModel/Parcel
<span class="terminal-status-green">✓   Load SemanticModel/Parcel                                                                              5.0s</span>
  Execute                                                                                                  5.0s
<span class="terminal-status-green">✓ Load                                                                                                     5.3s</span>

<span class="terminal-status-green">load succeeded: SemanticModel/Parcel</span>

Load summary
<span class="terminal-status-green">    1 succeeded</span>
    0 failed
</code></pre>
</figure>
<!-- /cli-capture -->

Each model returns `Delivery Count = 2`, and each Report card shows **2**, confirming that the refreshed data reaches the Report. (Reports have no Load or Test step of their own.)

An unrelated `byConnection` pointing to an external model stays untouched — Weaver does not rewrite external connections into development or production mappings. See [Report binding rules](../reference/power-bi/requirements-and-compatibility.md#report-binding) for same-name model precedence and catalogue-backed Report-only builds.

The Report now follows its model into each workspace without editing the source files. When you also need to move Lakehouse or Warehouse sources between environments, see [workspace and environment mappings](../estate/environments/index.md) (changing destination names alone does not change source expressions or credentials). To work on the model definition itself, return to [Deploy a native model](../semantic-models/native-tmdl.md).

## Clean up { #remove-only-the-example-items }

When you are done, delete the example Reports and models from both workspaces.
