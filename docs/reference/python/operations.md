# Python operations

Call operations as functions on `weaver`. Each call resolves one workspace and returns a result or report object. Pass `session=` to reuse an open Session; without it, the operation opens and closes the Session it needs. A supplied Session remains open after the call. Inside [`weaver.workflow()`](session.md#workflows), an operation given no `session=` uses the workflow's Session and configuration.

A Session fixes the Fabric workspace. Operation arguments may supply a catalogue or Environment within that workspace, but cannot move the Session to another workspace. See [Session and workspace helpers](session.md) for reuse and discovery.

## Lifecycle calls

- `initialise` validates and creates a project and its requested Fabric items. Environment publication is optional.
- `build` reads project source and normally deploys it. `dry_run=True` returns the canonical read-only preview with no retained bundle, whose `preview.summary()` is the CLI's dry-run text; `bundle_only=True` retains a destination-bound bundle without installation. They cannot be combined. `rebuild=`, `no_rebuild=`, `no_impact=` and `build_selection=` override per-object Build selection for that call, and `confirm=` accepts a callback when `rebuild` overrides `Prohibit rebuild` on a Table or Folder. Without `confirm=` the Build proceeds, a false return cancels it, and a dry run never asks. Build sources and Power BI items in separate calls.
- `load` runs installed Table/Folder work and semantic-model refresh. `items` is a hard boundary; `names` is whole-name case-insensitive regex selection. Optional `ancestors`/`descendants` expand the original seeds separately within that boundary. Without a catalogue only explicit semantic-model refresh is available.
- `test` runs installed validations or source/file validations with `files=` or no catalogue. `names=` filters by repeated whole-name regex; `stale=True` runs only installed validations Health does not call Green; `source=` supplies project context. It returns the completed report even for findings or invalid validations; inspect `succeeded` and `status`.
- `health` reads catalogue and physical state. `inventories=False` omits physical inventory reads.
- `execute` runs ad hoc T-SQL, Spark SQL, Python or DAX against one item and records nothing. See [`weaver execute`](../cli/execute.md).

The operation model and state transitions are in [How Weaver works](../../getting-started/how-weaver-works/index.md). For command output, interaction policy and exit status, use the [CLI reference](../cli.md).

## Plan before changing state

`plan_mirror` resolves source, destination and item selection without reading Fabric. `check_mirror` checks that plan against the source catalogue without changing Fabric. `check_mirror(plan, read_rows=False)` leaves the rows of a source catalogue in another workspace unread, so the plan can be previewed but not mirrored. `mirror` executes a checked plan, emptying destination targets before copying or rebinding state; `dry_run=True` stops after checking and returns a preview whose `summary()` shows what each destination would lose and borrow.

`plan_wipe` settles target order and catalogue disposition. It reads the catalogue when no targets are named and estate discovery is required. `wipe` executes the settled plan; `dry_run=True` reports the work without emptying targets.

`plan_unbind` reads installed claims and physical presence; `unbind` removes those claims without changing physical items. It requires explicit physical targets and a catalogue.

Build, Load and Test accept positive integer `concurrency=` as a total invocation cap, in addition to configured resource limits. `load(ignore_stability_threshold=True)` waives only declared delete/update thresholds for that call, not the reject threshold, key checks, failure policy or selection. `load(fault_tolerant=True)` lets each Table's and Folder's `Fault tolerance` decide what its failure does; see [fault tolerance](../operation-behaviour/load.md#fault-tolerance).

Every operation that takes `dry_run=True` returns the text the CLI prints for `--dry-run` from its result's `summary()`, or from `preview.summary()` for Build; see [dry runs](../cli.md#dry-runs).

Keep a reviewed plan object when approval and execution happen in separate code paths. Passing a settled wipe plan together with new planning arguments is rejected.

<!-- BEGIN GENERATED PYTHON -->

## Public exports

### `weaver.build`

```python
weaver.build(source=None, *, items: str | Sequence[str] | None=None, workspace: str | None=None, catalogue: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, data_sources=None, bind_data_sources: bool=False, dry_run: bool=False, bundle_only: bool=False, bundle_path: str | Path | None=None, concurrency: int | None=None, rebuild: str | Sequence[str] | None=None, no_rebuild: str | Sequence[str] | None=None, no_impact: str | Sequence[str] | None=None, build_selection=None, confirm=None, session=None) -> BuildResult
```

### `weaver.check_mirror`

```python
weaver.check_mirror(plan: MirrorPlan, *, session=None, read_rows: bool=True) -> ResolvedMirror
```

### `weaver.deploy_catalogue_dashboard`

```python
weaver.deploy_catalogue_dashboard(*, catalogue: str | Sequence[str] | None=None, name: str | None=None, workspace: str | None=None, workspace_config: str | Path | None=None, import_mode: bool=False, dry_run: bool=False, session=None) -> CatalogueDashboardResult
```

### `weaver.execute`

```python
weaver.execute(engine: str, item: str, command: str | None=None, *, file: str | Path | None=None, workspace: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, limit: int=DEFAULT_LIMIT, session=None) -> ExecuteResult
```

### `weaver.export_catalogue_dashboard`

```python
weaver.export_catalogue_dashboard(path: str | Path, *, name: str | None=None, workspace: str | None=None, workspace_config: str | Path | None=None, session=None) -> CatalogueDashboardExport
```

### `weaver.health`

```python
weaver.health(items: str | Sequence[str] | None=None, *, as_of: str | datetime | None=None, workspace: str | None=None, catalogue: str | Sequence[str] | None=None, workspace_config: str | Path | None=None, inventories: bool=True, session=None) -> 'HealthReport | JoinedHealthReport'
```

### `weaver.initialise`

```python
weaver.initialise(project_folder, *, workspace: str | None=None, catalogue: str | None=None, environment: str | None=None, lakehouse: str | None=None, warehouse: str | None=None, semantic_model: str | None=None, example: str | None=None, publish_environment: bool=False, install_weaver: bool | None=None, dry_run: bool=False, session=None, client=None) -> InitialiseReport
```

### `weaver.load`

```python
weaver.load(items: str | Sequence[str] | None=None, *, names: str | Sequence[str] | None=None, ancestors: bool=False, descendants: bool=False, source=None, workspace: str | None=None, catalogue: str | Sequence[str] | None=None, environment: str | None=None, workspace_config: str | Path | None=None, fault_tolerant: bool=False, dry_run: bool=False, reload: bool=False, ignore_stability_threshold: bool=False, stale: bool=False, as_of: str | datetime | None=None, concurrency: int | None=None, session=None) -> LoadRunReport
```

### `weaver.mirror`

```python
weaver.mirror(items: str | Sequence[str] | None=None, *, no_item: bool=False, plan: MirrorPlan | ResolvedMirror | None=None, workspace: str | None=None, catalogue: str | None=None, mirror: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, dry_run: bool=False, session=None) -> MirrorResult | MirrorPreview
```

### `weaver.plan_mirror`

```python
weaver.plan_mirror(items: str | Sequence[str] | None=None, *, no_item: bool=False, workspace: str | None=None, catalogue: str | None=None, mirror: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, session=None) -> MirrorPlan
```

### `weaver.plan_unbind`

```python
weaver.plan_unbind(targets: str | Iterable[str], *, workspace: str | None=None, catalogue: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, prune_log: bool=False, session=None) -> UnbindPlan
```

### `weaver.plan_wipe`

```python
weaver.plan_wipe(targets: str | Iterable[str]=(), *, workspace: str | None=None, catalogue: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, unbind: bool=False, catalogue_action: str | None=None, preserve_data_source: bool=False, session=None) -> WipePlan
```

### `weaver.test`

```python
weaver.test(items: str | Sequence[str] | None=None, *, names: str | Sequence[str] | None=None, files: str | Path | Sequence[str | Path] | None=None, source=None, workspace: str | None=None, catalogue: str | Sequence[str] | None=None, environment: str | None=None, workspace_config: str | Path | None=None, dry_run: bool=False, stale: bool=False, concurrency: int | None=None, session=None) -> ValidationRunReport
```

### `weaver.unbind`

```python
weaver.unbind(targets: str | Iterable[str]=(), *, plan: UnbindPlan | None=None, workspace: str | None=None, catalogue: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, prune_log: bool=False, dry_run: bool=False, session=None) -> UnbindResult
```

### `weaver.wipe`

```python
weaver.wipe(targets: str | Iterable[str]=(), *, plan: WipePlan | None=None, workspace: str | None=None, catalogue: str | None=None, environment: str | None=None, workspace_config: str | Path | None=None, unbind: bool=False, catalogue_action: str | None=None, preserve_data_source: bool | None=None, dry_run: bool=False, session=None) -> WipeResult
```

<!-- END GENERATED PYTHON -->
