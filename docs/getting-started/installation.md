# Installation

Weaver is a Python package that provides both a command-line tool and a Python library. It needs Python 3.11 or later. A project virtual environment keeps its installation separate from your other Python work.

<span id="install-the-documented-snapshot"></span>

## Install Weaver

```bash
python -m pip install --upgrade weaverstack
```

```bash
weaver --version
```

`weaver --help` lists the available commands.

<span id="configure-fabric-access"></span>

## Sign in to Fabric

The `weaver` command uses the first credential it finds: a configured service principal, then an existing Azure CLI sign-in, then interactive browser sign-in. On a desktop, either sign in with the Azure CLI first or let the first command open a browser:

```bash
az login
```

The account or service principal needs a role in the workspace. Contributor covers most Build and Load work, while model ownership, default-Environment updates and source access have extra requirements; day-to-day development does not need tenant administration. [Permissions](../reference/permissions.md) lists what each command needs, including any tenant settings an administrator may have to enable. [Unattended execution](../estate/automation-and-deployment/index.md) covers service principals and `--non-interactive` for scheduled jobs.

## Model and Report access

Semantic models and Reports can run in an existing, suitably licensed Power BI workspace without a Fabric Warehouse, Lakehouse or Catalogue. Fabric data workloads need Fabric capacity. See the [two operating modes](../semantic-models/index.md#two-ways-to-use-weaver-with-power-bi) and [model and Report requirements](../reference/power-bi/requirements-and-compatibility.md).

<span id="when-the-preview-needs-a-hosted-runtime"></span>

## Publish the Fabric runtime

Lakehouse Python and Spark SQL run in Fabric Spark, so the Fabric Environment needs the same Weaver version you installed locally. The [first Lakehouse task](../lakehouse/python.md#check-build-and-load) publishes it with one command before its first Build. Warehouse T-SQL and Power BI-only work do not need it.

## Next

[Start with a first task](index.md). The [Warehouse Table and View](../warehouse/first-project.md) is the shortest first result.
