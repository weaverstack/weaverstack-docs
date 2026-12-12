# Build bundles and controlled installation

A build bundle splits installation planning from installation execution. One step reads your reviewed project and target workspace and writes a frozen bundle of actions and payloads; a second step transfers that bundle and installs it without reopening the project repository.

```text
check source
→ plan bundle for destination
→ review and transfer
→ install frozen work
→ Load → Test → Health
```

Each bundle is bound to the specific destination it was planned for and cannot be retargeted to another environment later.

## Inspect without retaining a bundle

After an initial deployment, `weaver build . --dry-run` previews the planned targets, physical actions, deletions and runtime changes without creating items or keeping a bundle on disk.

Use `--bundle-only` when you want to write a deployable bundle to disk. You cannot combine `--dry-run` and `--bundle-only`, and neither mode creates missing Power BI targets (run a normal Build when you need Weaver to create missing semantic models or Reports).

## Check source before planning

Run `weaver check` against the reviewed commit first to catch syntax or declaration errors locally without calling Fabric.

Record the commit or source revision alongside the bundle for traceability — the bundle holds generated installation inputs rather than a copy of your repository.

## Plan against the intended destination

`weaver build --bundle-only` reads the destination catalogue and physical inventory to work out what is new, changed, affected or removable, then freezes:

- the selected physical targets;
- ordered installation sequences and actions;
- generated payloads;
- destination-specific catalogue updates; and
- integrity hashes for payload-bearing actions.

Planning therefore requires read access to the destination even though it makes no changes. Generate a separate bundle for each destination; editing `workspace-config.yml` later does not change the targets already frozen in a bundle.

## Review and transfer one complete artifact

Review the planned selection and target workspace, then move the complete bundle directory (or local bundle archive) through your normal release artifact store, keeping the manifest and payloads together.

Do not edit the manifest or payloads after planning. `weaver install` checks the bundle format, structure and payload checksums before running any action. See the [Build bundle reference](../../reference/build-bundle-format.md) for the exact files, fields and validation rules.

Bundles contain no credentials; the installation step authenticates independently to the target workspace.

## Install frozen work without replanning

`weaver install` loads and verifies the bundle, opens the connections it needs, and executes the frozen actions in order. It does not:

- re-read project source;
- rediscover dependencies;
- recalculate Build impact;
- override the bundle's physical targets from another configuration file; or
- switch to a different catalogue or Fabric Environment.

If your source files, bindings or destination state change, generate a new bundle.

If an action fails during installation, the actions that depend on it are blocked while independent actions finish. Already-applied changes stay in place, and the catalogue is not updated for that installation. Inspect the report and destination state to decide whether to fix the cause and re-run Install or plan a fresh bundle.

## Continue the lifecycle at the destination

Installing a bundle updates definitions and catalogue records without loading data or running validations. Follow it with:

```text
Load → Test → Health
```

Keep the bundle ID, source commit and Health output together if you need an audit trail linking review, installation and runtime results.

See [`build`](../../reference/cli/build.md) and [`install`](../../reference/cli/install.md) for command syntax, [Build behaviour](../../reference/operation-behaviour/build.md) for installation rules, and [Sessions and execution contexts](sessions-and-hosts.md) for unattended execution and credentials.
