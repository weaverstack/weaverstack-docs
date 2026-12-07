# Running Python in Fabric

Python and Spark SQL run in Fabric Spark, which needs Weaver's packages in a published Fabric Environment. You only need to republish that Environment when its packages or Weaver version change; editing a Table, Folder or validation just takes Check and Build.

The [first Python task](python.md) creates `Environment/Weaver.Environment` and publishes it before the first Build. This page covers how that runtime binding works and when to update it. The [incremental load guide](incremental.md) reuses the same Environment and `Landing` binding.

## Bind the runtime you will use

Here is a complete configuration for the `Landing` Lakehouse:

```yaml title="workspace-config.yml"
workspace: Parcel Development
environment: Weaver
catalogue: Warehouse/Catalogue

targets:
  Lakehouse/Landing: Landing
```

In your project, Initialise writes these workspace and target bindings. The `environment` field chooses which Fabric Environment Spark attaches to; it does not create or publish it. See [Workspace and environment mappings](../estate/environments/index.md) for switching between development and production workspaces.

Local `weaver check` runs without a Fabric runtime. Desktop Lakehouse Build, Load and Test all use hosted Spark (including for Spark SQL), and Build verifies the hosted runtime before making any changes, even though Build does not run your `read()` methods. Load imports your installed Table and Folder code; Test runs installed validations.

## Use a shared Environment

`environment` can point to an Environment in another workspace using `Workspace/Name` — for example, a shared Weaver Environment maintained by a platform team:

```yaml title="workspace-config.yml"
environment: Platform/Weaver
```

Spark work attaches that shared Environment. The running identity needs Read permission on it, and both workspaces must share the same capacity and network security settings or the session will fail to start. Pool and compute settings still come from the workspace running the job, and only the project that defines the Environment publishes it. See [Microsoft's attachment requirements](https://learn.microsoft.com/en-us/fabric/data-engineering/create-and-use-environment#attach-an-environment-to-a-notebook-or-a-spark-job-definition).

## Publish the matching packages

Keep your local Weaver version and the Fabric Environment on the same release. From the `parcel` project folder:

```bash
weaver fabric environment publish \
  --path Environment/Weaver.Environment \
  --workspace-config workspace-config.yml
```

This creates or updates the Environment, adds your installed Weaver version to its package list, and waits for Fabric to finish publishing (typically five to seven minutes). If the Environment already matches and is published, Weaver skips republishing.

If the Environment was created in the Fabric portal and has no local definition directory, you can publish against that existing Environment directly:

```bash
weaver fabric environment publish Weaver
```

Run it from the project folder so Weaver picks up the workspace from `workspace-config.yml`. See [Fabric Environment definition](../reference/configuration-files/fabric-environment.md) for the directory layout, libraries and portal-created Environment rules. Inside a Fabric Notebook, install or attach the matching package to the Notebook's own runtime rather than starting a separate remote Spark session.

## Runtime updates and project updates {#keep-the-runtime-and-project-changes-separate}

Republish the Environment only when you change its libraries or upgrade Weaver. Day-to-day edits to Python Tables, Folders, Spark SQL, Tests or Assumptions only need Check and Build.

Before modifying Fabric items, Build verifies that the hosted runtime has a matching Weaver version, supported plan format, writer version and executor capabilities.

Return to [the first pipeline](python.md#check-build-and-load), or see [the development cycle](../estate/development-cycle.md) for day-to-day edits. See [Session and runtime behaviour](../reference/operation-behaviour/session-runtime.md) and [Environment CLI](../reference/cli/fabric-environment.md) for the exact runtime and publication reference.
