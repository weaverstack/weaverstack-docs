# Semantic-model annotations

Annotations are native TMDL declarations. Weaver recognises the following seven names in its reserved namespace. Unknown names in `Weaver` are errors; annotations in an undefined project namespace remain native. Names must match exactly. Built-ins run on the final composed model, with file and line diagnostics.

| Annotation | Scope | Value | Phase/effect |
| --- | --- | --- | --- |
| `Weaver.Source` | table | canonical managed relation | schema; lineage, and source generation when no partition is authored |
| `Weaver.BaseSemanticModels` | model | one local model name per non-blank line | composition directive, not a handler |
| `Weaver.MeasureTable` | table | exactly `true` | schema; calculated measure selector table |
| `Weaver.Switch` | measure | one measure reference per non-blank line | post-schema; generated value and dynamic format expressions |
| `Weaver.AutoHideColumns` | model or table | one case-sensitive glob per non-blank line | post-schema; sets matching columns' `isHidden` |
| `Weaver.AutoHideForeignKeys` | model | exactly `true` or `false` | post-schema; hides relationship many-side columns when true |
| `Weaver.Exclude` | table or column | exactly `true` or `false` | post-schema; removes the addressed object when true |

Omission leaves the behaviour off. For `Weaver.AutoHideForeignKeys` and `Weaver.Exclude`, `false` is a no-op rather than an instruction to undo an earlier native edit, though a local `false` overrides shared policy before handlers run. Annotations are processed by Weaver at Build time rather than by the Fabric service.

## `Weaver.Source`

```tmdl
table Deliveries
    annotation 'Weaver.Source' = Warehouse/Operations/Parcel.Deliveries
```

The value must be `Warehouse/<item>/<schema>.<object>` or `Lakehouse/<item>/Tables/<schema>.<object>`. Lakehouse `Files` and bare or workspace-qualified relation names are unsupported. The annotation declares the source relation and managed lineage; it does not load that relation.

For a table with authored partitions, Weaver retains the native partition, mode and authored column types. The declaration records lineage and available descriptions without replacing M or generating every source column. Lineage can be declared without a catalogue for a known source item, whereas managed-source metadata generation requires a catalogue.

For a table without an authored partition, Build needs the resolved source endpoint and column metadata. Build the managed source first, then the model with catalogue integration. Source columns are generated and refined by authored columns, matched by `sourceColumn` or name. An unmatched authored column must be calculated. Unsupported source types fail; source housekeeping audit and signature columns are omitted unless explicitly authored. Existing table and column descriptions win; otherwise available source descriptions and notes fill them.

Generated partitions use M navigation in a model with `defaultMode: import`; otherwise generation supplies Direct Lake entity partitions. Their shared SQL expression is reused for tables reading the same item. Direct Lake still requires its service, capacity and source prerequisites, and a source annotation does not grant credentials. See [source mapping](requirements-and-compatibility.md#source-mapping-and-connections).

## `Weaver.BaseSemanticModels`

```tmdl
model Model
    annotation 'Weaver.BaseSemanticModels' =
        Foundation
        Measures
```

Non-blank lines name local definitions in the same Power BI group, optionally double quoted. Raw bases merge in listed recursive order before the final policy and overlay. Missing or non-local bases, self-reference, cycles and repeated ancestors fail. This does not select a physical base for deployment or inherit base validations. See [composition precedence](tmdl.md#compose-named-models).

## `Weaver.MeasureTable`

```tmdl
table 'Measure selector'
    annotation 'Weaver.MeasureTable' = true
```

Use a bare table. This creates an Import calculated partition from `INFO.VIEW.MEASURES()` with string columns `Measure name`, `Expression`, `Format string definition`, `Description`, `Display folder`, `Table` and `Data category`. It retains separately authored visibility. Ordinary `DataType` and `FormatString` projections are not generated. `false` is rejected.

An authored partition cannot be replaced. The only permitted existing partition is the exact generated same-name calculated partition with the generated expression. Native DAX and function availability and refresh remain service requirements.

## `Weaver.Switch`

```tmdl
ref table Metrics
    measure 'Selected measure' = 0
        annotation 'Weaver.Switch' =
            Metrics[Delivery count]
            Metrics[Late count]
```

Exactly one table in the completed model must carry `Weaver.MeasureTable`. Each reference is `Table[Measure]` (native quoted table names allowed) or a unique unqualified measure name, optionally bracketed. Lookup ignores case. At least one reference is required.

The generated value expression switches on `SELECTEDVALUE('<selector>'[Measure name])`. The dynamic format expression switches by the same measure-name labels, taking a referenced measure's usable dynamic format or its static `formatString`. Missing or ambiguous references, duplicate selector labels, references to another Switch measure and measure-context-dependent formats (`SELECTEDMEASURE`, `SELECTEDMEASURENAME`, `SELECTEDMEASUREFORMATSTRING`, `ISSELECTEDMEASURE`) fail. Qualified references do not permit two identical selector labels from different tables.

This generates a measure, not a calculation group. Shared native calculation groups can be authored in TMDL; no built-in calculation-group annotation is supplied.

## `Weaver.AutoHideColumns`

```tmdl
model Model
    annotation 'Weaver.AutoHideColumns' =
        *Key
        Internal*
```

At model scope all tables are inspected; at table scope only that table. Values are newline-separated non-empty, case-sensitive native glob patterns (`*`, `?`, bracket classes), not regular expressions. Matches receive `isHidden = true`; non-matches are not unhidden. It runs after source generation so inferred columns can match too.

## `Weaver.AutoHideForeignKeys`

```tmdl
model Model
    annotation 'Weaver.AutoHideForeignKeys' = true
```

When true, native relationship cardinality selects each many-side column. Omitted cardinalities default to `from=many`, `to=one`. Both many sides of a many-to-many relation may be hidden. An unaddressable many-side endpoint fails with the relationship name. A model without relationships has no column to change. This only hides columns; it is not row-level or object-level security.

## `Weaver.Exclude`

```tmdl
ref table Deliveries
    ref column InternalKey
        annotation 'Weaver.Exclude' = true
```

When true, deletes the table or column and its native references. Exclusion is checked as absence on deployed readback; source inference does not reintroduce an excluded generated column. Removing an object can leave unrelated authored DAX references invalid, so verify the final model. `false` retains the object without recreating anything absent from the composed source. Exclusion does not replace access controls or security checks.

See [Python extension API](../python/semantic-models.md) for custom namespaces, trusted-code boundaries and `schema`/`post_schema` ordering.
