# Troubleshooting

Start from the same workspace configuration as the failed command. Keep its report, exit status and workflow identifier, and do not edit catalogue rows to repair state.

## Check fails

Run Check from the project root:

```bash
weaver check
```

Check is local. Correct the first path, identity, metadata, SQL shape or dependency error it reports, then rerun it. Do not proceed to Build until Check succeeds.

A successful Check shows that Weaver can parse your project. It does not execute your authored code or prove Fabric access, permissions or remote Python imports.

## Build fails

Read the Build report in action order, because completed actions may already have changed physical objects. Build does not roll them back when a later action fails.

1. Run `weaver check` and correct source errors.
2. Confirm that the selected configuration names the intended catalogue and targets.
3. Correct the first failed declaration, permission or Fabric condition.
4. Rerun the same Build selection.
5. Run Health.

```bash
weaver build . --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

The rerun starts fresh from the current state in Fabric rather than resuming the failed run. If Health reports an incomplete or inconsistent catalogue, save the report rather than editing catalogue tables by hand or running Wipe to fix a Build error.

## Load fails

The Load report distinguishes failed, pruned and pending work. Correct the reported data, code, runtime or permission condition, then preview and rerun the intended item boundary:

```bash
weaver load \
  --dry-run \
  --workspace-config workspace-development.yml

weaver load \
  --workspace-config workspace-development.yml
```

A retry is a new Load against the state the previous run left. If you changed source during the correction, Build it first. Without fault tolerance, the first execution failure stops new scheduling; completed work remains applied. With it, work beneath a failure runs on the failed load's last published state or is pruned, according to that load's `Fault tolerance`. See [Recover failed work](../recovery/index.md) for stale catch-up and deliberate Table reconstruction.

## Test cannot run

A validation that could not execute (`invalid`) is different from one that ran and found bad data. For an execution error, fix the reported query, binding, permission or runtime issue.

If you edited the Test or Assumption file, run Check and Build before rerunning Test:

```bash
weaver check
weaver build . --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
```

Catalogue-mode Test runs installed validations; file mode (`--file`, or a workspace without a catalogue) reads local files without updating catalogue history. For a failing validation, inspect the diagnostic rows and fix the underlying data or expectation, then rerun Test.

## Health is Amber

Amber usually means work is pending or stale rather than failed. Run Health, catch up stale Loads, run validations and check Health again:

```bash
weaver health --workspace-config workspace-development.yml
weaver load --stale --workspace-config workspace-development.yml
weaver test --workspace-config workspace-development.yml
weaver health --workspace-config workspace-development.yml
```

Rebuilt Tables, Folders and validations start Pending until their next Load or Test. If a validation is stale because its inputs changed, run Load first and then Test.

## Health is Red

Check which section caused Red:

- **Load**: correct the failed or blocked work, then rerun the intended Load boundary. A load beneath a failure is Amber until the failed load succeeds and it runs again.
- **Tests**: correct the data or validation expectation, then rerun Test.
- **Build**: reconcile the source and physical installation with Build; missing or contradictory catalogue state is not repaired by Load or Test.

Run Health again afterwards to confirm the issue is cleared.

## Runtime or authentication fails

Run `weaver doctor` to test authentication and Fabric access independently of your project:

```bash
weaver doctor --workspace "Parcel Development"
```

Doctor checks credentials and Fabric endpoints for the named workspace; it does not read `workspace-config.yml` or validate your catalogue or target bindings.

For authentication failures, check your credential setup and workspace role. Non-interactive runs never fall back to browser sign-in.

For Python Load or Test failures, confirm that `workspace-config.yml` names an existing Environment whose latest definition has been published:

```bash
weaver fabric environment publish \
  --path Environment/ParcelRuntime.Environment \
  --workspace-config workspace-development.yml
```

After publishing finishes, rerun the failed Load or Test. Warehouse T-SQL work does not need a Fabric Environment, whereas desktop Lakehouse Build, Load and Test (including Spark SQL) all need a matching published Weaver runtime. See [Workspace and environment mappings](../environments/index.md).

For exact command outcomes and catalogue details, see [Operation behaviour](../../reference/operation-behaviour/index.md) and [Reading the catalogue](../../reference/catalogue-tour.md).

## Windows output is garbled or cannot be decoded

Weaver configures stdout and stderr as UTF-8 even when Windows assigns a legacy console code page, so you do not need a system-wide UTF-8 setting. If a command still fails with an encoding error, note the command, terminal and `weaver --version`.

When capturing Weaver output programmatically, decode it as UTF-8 (for example, pass `encoding="utf-8"` to Python's `subprocess.run`). If an older Python launcher or wrapper fails before Weaver starts, set `PYTHONUTF8=1` for that process and rerun.
