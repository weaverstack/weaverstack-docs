# `weaver catalogue-dashboard`

Catalogue Dashboard creates or updates the Catalogue Dashboard's SemanticModel and Report, both under one name, in the workspace the command runs against, and refreshes the model. Each catalogue given is read in its own workspace and never written, and nothing about the Dashboard is recorded in a catalogue. Initialise, Build, Wipe and Mirror do not manage the Dashboard’s model or Report.

```bash
weaver catalogue-dashboard --name "Catalogue Dashboard" --workspace-config workspace-development.yml
```

`--catalogue` defaults to `catalogue:` and `--name` to `catalogue_dashboard:` in workspace configuration. Repeat `--catalogue` to read several catalogues, in the order the pages list them. Up to ten are read over Direct Lake; more require `--ImportMode`, which imports them through each catalogue's SQL endpoint. Import binds each endpoint to the one connection that reaches it; when none does, the command reports a warning and does not refresh the model, and when several do, it fails naming them.

Refused before any change: a catalogue given twice, a catalogue that cannot be read or lacks a table or column the Dashboard reads, a name that `targets:` deploys a model or Report to, and an existing model or Report of that name that is not a Catalogue Dashboard. A dry run reads the catalogues, resolves the items and changes nothing. It prints the plan in the [shared dry-run frame](../cli.md#dry-runs): whether the model and Report are created or updated, and the catalogues it reads, which are never changed. In Import mode it warns that updating the model clears its imported data until the deployment's refresh imports it again, and that the model stays empty if no connection reaches a catalogue's SQL endpoint; for a new Import model it says to create a cloud connection to each catalogue's SQL endpoint first.

This dry run updates a Dashboard that already reads two catalogues, one in its own workspace and one in another:

<!-- cli-capture: {"id": "211-dashboard-dry-run", "title": "Catalogue Dashboard dry run · two catalogues"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Catalogue Dashboard dry run · two catalogues">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Catalogue Dashboard

  Check the catalogues                                                     1.9s
  Resolve the Dashboard&#x27;s items                                           21.2s
<span class="terminal-status-green">✓ Catalogue Dashboard                                                     23.0s</span>

Catalogue dashboard plan (dry run) — Workspace Parcel Development

Catalogue Dashboard
  Update
    1 semantic model, refreshed after deployment
    1 report

Catalogues
  Keep
    2 catalogues, read over Direct Lake, never changed
      Parcel Development/Warehouse/Catalogue
      Parcel Production/Warehouse/Catalogue

Run weaver catalogue-dashboard without --dry-run to deploy it.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

`export` writes the deployed Dashboard's pages as static HTML to `--path`, a local folder or a OneLake `abfss://` location: `index.html` and one file per page. It reads the model through the Power BI `executeQueries` API, so it needs the deployed Dashboard and the tenant's Semantic Model Execute Queries REST API setting. See [permissions](../permissions.md).

See [Catalogue Dashboard](../../estate/catalogue-dashboard.md) for what the pages show, the Filters pane and the HTML Content requirement.

## Support and compatibility

The Report is provided on a best-effort basis. Its pages require the HTML Content custom visual; the [deployment guide](../../estate/catalogue-dashboard.md#the-html-content-visual) explains tenant setup and static export as an alternative.

<!-- BEGIN GENERATED CLI -->

## `weaver catalogue-dashboard`

### Synopsis

```text
weaver catalogue-dashboard [-h] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] [--catalogue REFERENCE] [--ImportMode] [--name NAME] [--dry-run] [--json] [--non-interactive] {export} ...
```

### Positional arguments

`{export}`
: No description is provided by the parser.

### Options

`-h, --help`
: show this help message and exit

`--workspace WORKSPACE`
: Fabric Workspace name.

`--workspace-config WORKSPACE_CONFIG`
: Workspace configuration file.

`--catalogue REFERENCE`
: A catalogue Warehouse to read, as Workspace/Warehouse/Name or Warehouse/Name. Repeat for each catalogue, in the order the Dashboard lists them. Defaults to catalogue: in workspace configuration.

`--ImportMode`
: Import the catalogues instead of reading them over Direct Lake. Required for more than ten. Each SQL endpoint needs a connection the model can refresh with.

`--name NAME`
: The SemanticModel and Report to deploy to. Defaults to catalogue_dashboard: in workspace configuration.

`--dry-run`
: Resolve the catalogues and the Dashboard's items without changing them.

`--json`
: Emit the result as JSON.

`--non-interactive`
: Do not read stdin, wait for a keypress or open browser sign-in. Missing authorisation or required input is an error.

## `weaver catalogue-dashboard export`

### Synopsis

```text
weaver catalogue-dashboard export [-h] [--workspace WORKSPACE] [--workspace-config WORKSPACE_CONFIG] --path PATH [--name NAME] [--json] [--non-interactive]
```

### Options

`-h, --help`
: show this help message and exit

`--workspace WORKSPACE`
: Fabric Workspace name.

`--workspace-config WORKSPACE_CONFIG`
: Workspace configuration file.

`--path PATH`
: Folder to write, local or a OneLake abfss:// location.

`--name NAME`
: The Dashboard to export. Defaults to catalogue_dashboard: in workspace configuration.

`--json`
: Emit the result as JSON.

`--non-interactive`
: Do not read stdin, wait for a keypress or open browser sign-in. Missing authorisation or required input is an error.

<!-- END GENERATED CLI -->
