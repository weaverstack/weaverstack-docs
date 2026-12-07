# Semantic models

Native PBIP and TMDL remain the authored model definitions. Weaver deploys them and applies optional conventions without rewriting those source files.

## Two ways to use Weaver with Power BI

### Power BI only — without a Catalogue

Native Power BI Semantic Models and Reports need no Fabric Warehouse or Weaver Catalogue. In this mode, Weaver deploys native definitions, applies shared TMDL conventions, composes model variants and supports DAX validation.

You need an existing Power BI service workspace with appropriate licensing and permissions. Without a Catalogue, Weaver operates directly on the selected models and Reports. It does not maintain centralised installed dependency state, execution history or estate-wide Health.

### Fabric estate — with a Catalogue

For a project with Fabric Lakehouses and Warehouses, a Fabric Warehouse serves as Weaver’s Catalogue. The native Power BI capabilities remain available, while Weaver can coordinate models with their managed data sources.

The Catalogue records installed definitions, dependencies, Load and refresh results, validations and operational state. This enables coordinated execution, recorded testing and Health across the managed estate.

### Switching modes later { #start-where-you-are }

Both modes use the same Weaver package and native Power BI project files. You can start with Power BI alone and add a Catalogue and managed data sources later without replacing your existing model and Report definitions.

The mode depends on whether a Catalogue is configured, not which licence you hold. See [requirements and the detailed mode matrix](../reference/power-bi/requirements-and-compatibility.md#mode-matrix) for service, licensing and capability details.

Start by [deploying a native model](native-tmdl.md) and adding an overlay to hide foreign keys. To reuse a convention across several models, move it into a [shared policy](shared-policy.md).

When a model needs Warehouse or Lakehouse data, see [Connect a managed Fabric source](managed-sources.md). To check measure results beyond a passing refresh, see [Validate a semantic model](validation.md).

For more specialised patterns, see [custom annotations](custom-annotations.md), [model variants](composition.md) and [authoring directly from TMDL](from-tmdl.md). [Reports](../reports/index.md) covers native Report deployment and bindings.
