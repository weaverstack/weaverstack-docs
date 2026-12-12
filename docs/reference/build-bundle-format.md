# Build bundle format

A retained Build bundle is frozen, destination-bound installation input. `weaver build --bundle-only` writes a local directory; `weaver install` accepts it or a `.weaver.zip` archive. Build preview (`--dry-run`) presents the canonical plan but retains no deployable bundle. Neither mode provisions missing Power BI targets.

This page documents Build bundle format **5**. Weaver accepts only format 5 (not older format 3 or 4 bundles), and future releases may introduce newer formats.

## Directory and archive

```text
bundle/
├── plan.yml
└── payload/
    └── <action-specific paths>
```

Payload bytes are written first and `plan.yml` last; no manifest means no loadable bundle. Payloadless actions have no file. `--bundle-path` requires bundle-only mode and an absent or empty destination. Without an explicit path, the returned bundle directory is kept on disk.

Install writes `install-report.yml` beside a directory bundle after execution (it is not part of the bundle input or identity). Archive Install extracts into a temporary directory and removes it afterward, so its sidecar report is temporary. Direct Build writes its report outside the temporary bundle.

An archive contains `plan.yml` and `payload/...` at its root, without an extra wrapper directory. The CLI does not create archives. Python archive helpers order paths, use DEFLATE level 9, timestamp `1980-01-01 00:00:00` and regular-file mode `0644`. Extraction rejects absolute paths, path traversal and symbolic links. URLs are not accepted as Install inputs.

## Manifest fields

| Field | Current shape |
| --- | --- |
| `format_version` | integer `5` |
| `bundle_id` | SHA-256 of canonical manifest with this field blank |
| `targets` | frozen target mappings |
| `sequences` | presentation groups containing target batches and actions |
| `execution` | frozen workspace, catalogue, Environment and Spark attachment |
| `build_envelope` | Build-specific repository, impact, runtime and publication metadata; nullable for generic mutation plans |
| `driver_contracts` | explicitly frozen extension driver declarations |
| `required_completion` | action IDs that must complete for plan success |
| `protected_scopes` | target-relative scopes protected against destructive overlap |

A target has required `id`, `kind`, `item_id`; optional `item_name`, `workspace_id`, `workspace_name`, `sql_endpoint_id`, `logical_item_type`, `logical_item_name` are omitted when absent. Kinds are `lakehouse`, `warehouse`, `semanticmodel`, `report`. Logical kind and name must be paired and agree with the physical kind. IDs are local manifest references; resolved service IDs and names are frozen rather than re-derived from a later configuration.

`execution` emits `workspace_name`, nullable `workspace_id`, `catalogue_target_id`, `environment`, `spark_home_target_id`. The last two target IDs reference the manifest's own targets. Environment is null or `{name, workspace, item_id}`; a qualified Environment keeps its owning workspace. Plans with no Spark work require no Spark attachment.

## Action graph

A sequence emits `number`, `description`, `batches`. A batch emits `id`, `target_id`, `actions`. Sequences and batches group actions for display rather than acting as global serial barriers; each action carries its own dependency edges.

| Action field | Meaning |
| --- | --- |
| `id`, `kind`, `executor` | unique identity, operation label and dispatch method |
| `resource_node_id` | logical subject or null |
| `payload`, `payload_sha256` | relative payload path and exact-byte SHA-256, or both null |
| `source_path` | optional authored relative path for diagnostics |
| `awaits_name_release` | emitted only when true for shortcut name reuse |
| `depends_on` | successful prerequisite action IDs |
| `settle_after` | known-terminal ordering IDs; failure may settle, uncertainty does not |
| `result_from` | null or `{action_id, result_type}` for a typed prior result |
| `certifies` | identities certified by successful action completion |
| `resources`, `exclusions` | frozen resource lanes and mutual-exclusion keys |
| `writes`, `destructive_scopes` | arrays of `{target_id, path}`; empty path means whole target |

Actions cover DDL, runtime uploads, pruning, catalogue publication, shortcut and SQL endpoint readiness waits, protected-mirror materialisation, semantic-model deployment and readback, and Report deployment and readback. (`resource_node_id` is the literal manifest key name for the logical object ID.) A payloadless `completion_gate` is an internal graph action omitted from normal installation summaries.

`build_envelope` holds Build-specific facts such as `repository_name`, `repository_signature`, `selection`, `omitted_nodes`, `target_changes`, `runtime_state`, `runtime_state_established`, certification and validation-definition decisions when present. Selection contains `impact` (`new`, `changed`, `impacted_descendants`, `requested`, `imported`, `set_aside`, `origins`, `through`), `kept`, `selected_for_drop`, `selected_for_build`, `overridden`, `materialised`, `deregistered`, and `directives` (the frozen `rebuild`, `no_rebuild` and `no_impact` lists, so a bundle-only Build carries its selection decisions to install). Omissions identify `node_id`, `reason` and optional `detail`; supported reasons are `target_unbound`, `depends_on_omitted_node`, `unsupported_executor`, `shortcut_unsupported`.

## Payloads

| Executor | Required suffix/form |
| --- | --- |
| `spark_sql` | `.spark.sql`, UTF-8 statement |
| `spark_sql_batch` | `.spark-sql-batch.json`, ordered SQL strings |
| `spark_table` | `.spark-table.json`, frozen table creation instruction |
| `tsql` | `.sql`, UTF-8 script |
| `tsql_batch` | `.tsql-batch.json`, ordered SQL scripts |
| `shortcut` | `.shortcut.json`, frozen create/remove instructions |
| `shortcut_readiness` | `.shortcut-readiness.json`, frozen readiness paths |
| `load_file` | `.payload`, exact bytes; `delete_file` is payloadless |
| `runtime_state` | `.runtime-state.json`, establish/invalidate instructions |
| `copy_files` | `.copy-files.json` |
| `materialise_mirror` | `.materialise-mirror.json` |
| `await_endpoint_objects` | `.endpoint-objects.json` |
| `semantic_model` | `.semantic_model.json` |
| `semantic_readback` | `.semantic_readback.json` |
| `semantic_catalogue` | `.semantic_catalogue.json` |
| `report_definition` | `.report_definition.json` |
| `report_readback` | `.report_readback.json` |
| `semantic_wipe` | `.semantic-wipe.json` |
| `folder`, `lakehouse_wipe` | payloadless |

Driver contracts can declare additional executor suffixes and completion policies internally. Always regenerate bundles with Weaver rather than editing manifests or payloads by hand.

## Integrity and refusals

Canonical JSON sorts keys and strips whitespace. `bundle_id` hashes destinations, execution context, graph edges, protection and completion declarations, Build metadata and payload checksums, with no timestamp. When `bundle_id` is present, Install recomputes it and verifies it against the manifest, and verifies every payload's SHA-256. These checksums detect corruption, not tampering — treat bundles as trusted build outputs.

Loading rejects unsupported formats, duplicate or unknown YAML fields, malformed required fields, duplicate IDs, unordered sequence numbers, invalid target kinds or paired identities, unknown or cyclic action references, invalid result/completion/protection rules, unsupported executors, actions referencing omitted nodes, and invalid payload paths or suffixes. Payload paths must start with `payload/`, contain no colon, backslash or NUL, and have no empty, `.` or `..` segments. Missing or corrupt payloads fail before any action runs.

## Install boundary

Install uses the workspace, Environment, catalogue and Spark attachment frozen in the manifest. The CLI does not accept workspace, target, catalogue or Environment overrides, and a reused Python Session targeting a different workspace is rejected. Install never reopens project source or replans — if the destination has drifted since the bundle was created, regenerate the bundle.

Before running Spark actions, Install checks that the target runtime matches Weaver's client version, plan format, Delta writer and executor capabilities. From a desktop, this probes the published Environment (a passing `--dry-run` or `--bundle-only` does not check runtime compatibility). See [Session runtime](operation-behaviour/session-runtime.md#fabric-environment-qualification).

The scheduler dispatches ready actions according to dependency edges, resource limits and exclusions. Independent branches can continue after known failures, while dependent publication or certification stops if its prerequisites fail. Uncertain mutation outcomes fail rather than replaying automatically. Install reports `succeeded`, `failed` and `skipped` actions with no rollback of earlier changes.

See [Build behaviour](operation-behaviour/build.md), [`weaver install`](cli/install.md) and [JSON output](ai-agents.md#json-output).
