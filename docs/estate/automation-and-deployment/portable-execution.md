# Portable execution between desktop and Fabric

Portability has three separate layers in Weaver:

- **Project portability** means Weaver reads the same documents from a local checkout or from a Fabric notebook's built-in Resources.
- **Operation portability** means you can run the public Build, Load, Test and Health operations through the desktop CLI or through the Python API in a Fabric notebook.
- **Installed-artifact portability** means built Lakehouse modules and Warehouse SQL objects execute in Fabric without a desktop process reopening the project.

The host supplies workspace discovery, credentials, storage and Spark. The project keeps the same logical item and document identities, and the selected catalogue remains the record of the installed source estate.

## 1. Project portability: use one source tree

Notebook Resources are ordinary project source. There is no notebook-specific Weaver project format. The documentation repository includes a coherent parcel estate under `examples/parcel-portability`. To follow this page, copy the contents of that directory into the notebook's built-in Resources as `project`, preserving this tree:

```text
Parcel-Estate.Notebook/
└── Resources/
    └── builtin/
        └── project/
            ├── Lakehouse/
            │   └── Landing/
            │       ├── Files/
            │       ├── Tables/
            │       └── assumptions/
            └── Warehouse/
                └── Operations/
                    └── programmables/
```

Inside that notebook, `builtin/` is the root of its built-in Resources folder:

```python
from pathlib import Path

import weaver

project = Path("builtin") / "project"
catalogue = "Warehouse/<catalogue-name>"
items = [
    "Lakehouse/Landing=Lakehouse/<physical-lakehouse-name>",
    "Warehouse/Operations=Warehouse/<physical-warehouse-name>",
]

result = weaver.build(
    project,
    catalogue=catalogue,
    items=items,
)
if not result.succeeded:
    raise RuntimeError(result.errors)
result.report()
```

Replace each angle-bracketed value with an existing physical item name in the notebook's workspace. The notebook's attached runtime must contain Weaver and any libraries your project imports. Build installs Python definitions but does not call their authored `read()` methods.

For the ordinary top-level operation calls shown on this page, Weaver discovers the workspace through a short chain:

1. an explicit `workspace=` or `workspace_config=` selects the base workspace;
2. otherwise Weaver uses `workspace-config.yml` in the process working directory;
3. otherwise Weaver reads the current Fabric workspace from `notebookutils.runtime`.

An explicit `catalogue=` or `environment=` overrides that field on the resolved workspace. Because workspace discovery only finds the workspace, pass `catalogue=` explicitly for Lakehouse and Warehouse operations. (Standalone Power BI deployment, refresh and file-mode Test work without a catalogue.) You can write a Fabric Environment as `<environment-name>` in the operation's workspace, or as `<owner-workspace>/<environment-name>` to attach a shared Environment from another workspace without changing which workspace the operation runs in.

A notebook running in its own workspace uses its active Spark session and notebook identity directly, with no `environment=` argument needed, provided its attached runtime has Weaver and your project's Python libraries installed. From a desktop, hosted Lakehouse Build, Load and Test run in Spark (including for Spark SQL) and need a matching published Environment selected by your config or `--environment`; Build checks runtime compatibility before making changes. Warehouse-only T-SQL and standalone Power BI do not start Spark.

## 2. Move the project both ways with Fabric Git

Fabric Git can include a notebook's built-in Resources folder. The setting is optional and off by default; you enable **Resources folder support in Git** for the notebook before `Resources/builtin/project` appears in the repository. Fabric's [notebook source-control documentation](https://learn.microsoft.com/fabric/data-engineering/notebook-source-control-deployment) describes that setting and its size limit.

**Fabric to desktop:** you commit the notebook and its built-in Resources from the Fabric workspace, then clone or update the connected branch. The same project is now an ordinary local directory, and you can Build it without conversion:

```bash
weaver build \
  "Parcel-Estate.Notebook/Resources/builtin/project" \
  --workspace-config "<path-to-workspace-config.yml>"
```

The selected workspace configuration must bind `Lakehouse/Landing`, `Warehouse/Operations` and the catalogue to the intended physical estate. A local checkout does not inherit the notebook's attached workspace or Environment.

**Desktop to Fabric:** you edit the files beneath `Resources/builtin/project`, commit and push them, then update the Fabric workspace from the connected branch. The notebook again resolves the project as `Path("builtin") / "project"` and can Build it with the first example.

Note that `weaver fabric notebook push` only pushes the notebook definition itself, not local Resources — use Fabric Git when the project lives in built-in Resources. Either way, the Weaver project files stay identical across desktop and Fabric.

## 3. Operation portability: change the entry point

The CLI and top-level Python package expose the core lifecycle through both entry points:

| Operation | Desktop CLI | Python in the attached Fabric workspace |
| --- | --- | --- |
| Build | `weaver build SOURCE` | `weaver.build(source, ...)` |
| Load | `weaver load ITEM...` | `weaver.load(items, ...)` |
| Test | `weaver test ITEM...` | `weaver.test(items, ...)` |
| Health | `weaver health --item ITEM` | `weaver.health(items, ...)` |

Logical item names, catalogue selection, installed bindings and selection rules behave the same through either entry point. Interactive prompts, confirmation and terminal formatting belong to the CLI, and some CLI helper commands have no direct Python counterpart (listed below).

Mirror and Wipe are also available in Python. Because both are destructive, inspect their plans before running them; see [Mirror behaviour](../../reference/operation-behaviour/mirror.md) and [Wipe behaviour](../../reference/operation-behaviour/wipe.md).

In an attached Fabric notebook, each top-level call picks up the current workspace, Spark runtime and notebook identity automatically, while you still pass `catalogue` explicitly. Build binds project items to physical Fabric items; Load, Test and Health then select the installed logical items:

```python
from pathlib import Path

import weaver

project = Path("builtin") / "project"
catalogue = "Warehouse/<catalogue-name>"
items = ["Lakehouse/Landing", "Warehouse/Operations"]
bindings = [
    "Lakehouse/Landing=Lakehouse/<physical-lakehouse-name>",
    "Warehouse/Operations=Warehouse/<physical-warehouse-name>",
]

build_result = weaver.build(
    project,
    items=bindings,
    catalogue=catalogue,
)
if not build_result.succeeded:
    raise RuntimeError(build_result.errors)

load_report = weaver.load(items, catalogue=catalogue)

test_report = weaver.test(items, catalogue=catalogue)
if not test_report.succeeded:
    raise RuntimeError(f"Test {test_report.status}")

health_report = weaver.health(items, catalogue=catalogue)
{
    "build": build_result.report(),
    "load": load_report.report(),
    "test": test_report.report(),
    "health": health_report.report(),
}
```

This attached-workspace path needs no desktop credential or `environment=` argument, as long as the attached runtime has Weaver and your project's Python dependencies. You can optionally pass a [Session](../../reference/python/session.md) to reuse context across calls.

The corresponding desktop sequence uses a `workspace-config.yml` that binds the same logical items and catalogue:

```bash
weaver build \
  "Parcel-Estate.Notebook/Resources/builtin/project" \
  --workspace-config "<path-to-workspace-config.yml>"
weaver load Lakehouse/Landing Warehouse/Operations \
  --workspace-config "<path-to-workspace-config.yml>"
weaver test Lakehouse/Landing Warehouse/Operations \
  --workspace-config "<path-to-workspace-config.yml>"
weaver health \
  --item Lakehouse/Landing \
  --item Warehouse/Operations \
  --workspace-config "<path-to-workspace-config.yml>"
```

Build records the physical bindings in the selected catalogue. Load, Test and Health follow those installed bindings until a later Build updates them.

Other CLI commands outside the table above:

- `weaver.initialise()` is available in Python as well as the CLI to scaffold a project and create requested Fabric items.
- `weaver doctor` and `weaver install` (for frozen bundles) are CLI-only commands.
- `weaver check` runs local project validation from the CLI.
- `weaver fabric environment publish` and `weaver fabric notebook push|run` are CLI helpers with no top-level Python equivalents.
- In Python, you write a workflow directly as a sequence of calls (optionally inside `with weaver.workflow():`).

See [Python operations](../../reference/python/operations.md) and the [CLI reference](../../reference/cli.md) for exact signatures and selection rules.

## 4. Installed-artifact portability: run built work in Fabric

Build deploys Lakehouse load modules under the target Lakehouse's `Files/_/Load` directory. Python-authored Folders and Tables stay importable Python modules, and Spark SQL Tables compile into generated Python modules with the same `Schema__Object` class names. These installed modules still import `weaver` at runtime (and re-running custom TMDL annotations likewise requires Weaver).

The notebook snippet below assumes Build has installed `examples/parcel-portability` into the notebook's attached `Lakehouse/Landing` (containing Folder `Parcel.Events`, Python Table `Parcel.Event`, Spark SQL Table `Parcel.CurrentStatus` and Assumption `Parcel.HasDestination`). Replace `<catalogue-name>` with your catalogue Warehouse:

```python
import sys

import weaver

catalogue = "Warehouse/<catalogue-name>"
destination = weaver.default_lakehouse(spark)
runtime_root = f"{destination.files_root()}/_/Load"
if runtime_root not in sys.path:
    sys.path.insert(0, runtime_root)

from Files.Parcel__Events import Parcel__Events
from Tables.Parcel__CurrentStatus import Parcel__CurrentStatus
from Tables.Parcel__Event import Parcel__Event
from assumptions.Parcel__HasDestination import Parcel__HasDestination

folder_result = Parcel__Events(
    spark,
    lakehouse=destination,
    catalogue=catalogue,
).load()

python_rows = Parcel__Event(
    spark,
    lakehouse=destination,
).read()
python_load = Parcel__Event(
    spark,
    lakehouse=destination,
    catalogue=catalogue,
).load()

spark_sql_load = Parcel__CurrentStatus(
    spark,
    lakehouse=destination,
    catalogue=catalogue,
).load()

violations = Parcel__HasDestination(
    spark,
    lakehouse=destination,
).read()
validation_report = weaver.test(
    "Lakehouse/Landing",
    names=r"Parcel[.]HasDestination",
    catalogue=catalogue,
)
```

Each call records a different level of state:

| Call | Catalogue required | Recorded effect |
| --- | --- | --- |
| Installed Table, Folder or Assumption `read()` | No | Runs the query or read logic directly without advancing a bookmark or writing Load/Test records. |
| Installed Table or Folder `load()` | Yes | Resolves the installed identity, records Load status, statistics and logs, and advances the bookmark on a clean load. |
| Installed validation `run()` | Yes | Resolves the installed validation and records Test status and logs. |
| `weaver.test(...)` | Yes | Selects installed validations through the catalogue and records estate-level Test results. |

You can call `read()` directly to inspect a Table, Folder or Assumption without touching catalogue state, whereas `load()` and `run()` require a catalogue so results stay recorded.

Warehouse objects are installed natively too: `Parcel.StatusEvent` becomes a Table with its generated load procedure, `Parcel.CurrentStatus` becomes a View, Assumptions become validation procedures, and Warehouse programmables such as `Parcel.RefreshSummary` install as ordinary stored procedures. Once built, they live and run inside the Warehouse without a desktop process staying connected.

## 5. Keep the lifecycle in Fabric

A full run can stay entirely inside Fabric:

```text
Fabric Git
    ↓
Notebook built-in Resources
    ↓
Fabric notebook with an attached runtime
    ↓
weaver.build() → weaver.load() → weaver.test() → weaver.health()
    ↓
Fabric-native Lakehouse and Warehouse state
```

A desktop is optional once you work this way: you can still use a local checkout for editing or CI/CD, or store the project in Fabric Git and build and run everything from Fabric notebooks.

You can run the same notebook from Fabric's job scheduler or a Fabric pipeline, configuring schedules, identity, capacity and retry policies in Fabric itself. See Microsoft's [Fabric job scheduler](https://learn.microsoft.com/fabric/fundamentals/job-scheduler) documentation for those settings.
