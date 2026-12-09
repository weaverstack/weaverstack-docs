# Live CLI capture inventory

Full live walkthrough and capture refresh: **17 October 2026 (Australia/Canberra)**. Every tutorial and estate page was followed in reader order against the disposable **Weaver Example** Fabric workspace, starting from an empty workspace. All terminal panels (now 78) were recaptured from that run; earlier captures from runtime `bf908f4` were removed.

## Execution provenance

- Runtime: scratch integration `afb5b31c36498aeb8b70927e7f723de054225d5e` = Weaver `feat/catalogue-dashboard` (`5ecccde`) + the runtime commits from weaverstack PR #222 (`80af419b`, `89e93c78`, `bf908f47`, `fb725f76`, `1521ab9b`) + three Initialise fixes found during this pass (below). The Parcel generator these docs depend on is **not in Weaver `main`**; it exists only in PR #222.
- Installed from a checkout wheel, then an editable checkout. The Fabric Environment was published with `--dev`. The docs show the PyPI command without `--dev`.
- Captures display the workspaces as `Parcel Development` and, for the second Report workspace (`Weaver Example Production`), `Parcel Production`. The managed-source captures (111–121) ran against `CatalogueBI`/`OperationsBI` in a separate Power BI-first project, so they would not overwrite the estate's Operations Warehouse; they display those items as `Catalogue`/`Operations`. Identifiers, run IDs, local paths and endpoint hosts are redacted. See the [manifest](docs/assets/cli-captures/manifest.json).
- SQL, DAX, definition and notebook observations are recorded separately in [readbacks](docs/assets/cli-captures/readbacks.json).

## Runtime fixes made during the pass

These are needed for the documented commands to work from a normal `pip install`. They are committed only in the scratch integration above and must land in Weaver before release:

1. **Bytecode in the installed example.** `pip` compiles the bundled Parcel `.py` files into `__pycache__`; the PR #222 example reader then fails with `UnicodeDecodeError` on any Lakehouse Initialise. Fix: skip `__pycache__`/`.pyc` when reading the example tree.
2. **Authored `shortcuts.yml` on extension.** Adding Landing to a Warehouse project that already has an authored physical Shortcut refused with "would overwrite … Choose another project folder". Fix: merge generated Shortcut mappings into the authored file when no destination conflicts (conflicts still refuse). Resolves the former connected-items TODO.
3. **Re-asked bindings on extension.** Interactive extension asked for the Catalogue and Environment again although `workspace-config.yml` bound them. Fix: the wizard takes configured bindings and existing items as answers.

## Coverage and outcomes

| Route | Result |
| --- | --- |
| Warehouse first project, Tests (failure and restore, file mode), incremental (insert, update+cancel, no-op, bookmarks) | Complete. |
| Lakehouse Python, Spark SQL, Tests, incremental with ParcelSourceArchive, notebook checks | Complete. The three notebook cells ran as real Fabric notebooks with the stated default Lakehouse attached; a deliberate failing control notebook reported Failed. |
| Connected items, mappings, Health, operate, selective runs including the branching Reporting graph, concurrency | Complete. |
| Session, workflow, bundle-only Build and Install | Complete (not shown as panels). |
| Reload, Mirror, materialisation after Mirror, re-mirror, Wipe preview and Wipe with `--unbind`, rebuild after Wipe | Complete. The first rebuild after Wipe hit a transient Fabric `Snapshot isolation transaction failed`; rerunning Build succeeded (documented on the Recovery page). |
| Native model, AutoHideForeignKeys, DAX Assumption (pass, fail, restore), shared policy, custom annotation and diagnostic, composition, standalone TMDL | Complete. Shared policy initially failed Build readback (`/model/tables/Display/partitions`); the documented calculation group now declares its `calculationGroup` partition. |
| Report deploy and two configurations | Bindings and DAX verified in one workspace. |
| Power BI-first project gaining a Catalogue and Warehouse | Complete through Build; the Catalogue-backed Build adopted the previously Catalogue-free `Parcel` model. |

## Previously blocked checks, now verified

| Former marker | How it was closed |
| --- | --- |
| `managed-refresh`, `parcel-native-source-refresh`, `dax-sql` | Created a shareable cloud SQL connection to the managed Warehouse endpoint with Workspace identity credentials, provisioned Weaver Example's workspace identity and gave it Contributor. `--bind-data-sources` bound it; ParcelWarehouse and the native Parcel model (ParcelStatus from Warehouse) refreshed; `Parcel.CurrentStatusReconciles` passed, failed at 3 against 2, and passed again after restore. |
| `report-workspaces` | Created the disposable `Weaver Example Production` workspace on the same trial capacity. Each configuration's Report binds to the model in its own workspace; both models return 2. |
| `report-rendering`, `report-cards` | Closed on the binding and DAX value (2). The rendered card was not viewed: Report export returns 403 on the trial capacity and the service UI was not signed in. |

No TODO markers remain on public pages.

## Product observations not changed in the runtime

- Initialise's closing hint always suggests `weaver fabric environment publish` and `weaver workflow full`, even for Warehouse-only projects.
- Errors in an interactive terminal stop at `Enter to retry, Esc to exit`; a pasted next line becomes the answer. Pages that pair an expected error with a restore command say to run them one at a time.
- Extending a project that contains the composition example's `ParcelBase.SemanticModel` adds a `SemanticModel/ParcelBase` target, which undoes the composition page's "no base target" setup.
- `weaver mirror --workspace-config workspace-development.yml` (no `mirror:` key) reports "mirror needs a destination catalogue", which does not point at the missing source.
- Build progress groups one Verify step as `SemanticModel/ParcelOperations, Report/ParcelExecutive` when deploying two variants.
- Health shows a never-run installed DAX Assumption as "the last run pending".

## Verification

`render_cli_captures.py --check` (78 panels), `sync_initialise_examples.py --check`, the four reference generators, the reference/journey/Report/estate/homepage/semantic/Lakehouse example gates, `check_item_routes.py`, `check_fabric_first_story.py` (against the PR #222 product site), the tool unit tests, and a strict MkDocs build all pass. `check_docs_refresh_examples.py` is pinned to fixture provenance `74b4d15` and refuses another checkout by design; it was not run. All 327 documented `weaver …` commands parse with the runtime's CLI parser.

## 0.12 capture pass, 3–4 December 2026

The 0.12 panels come from real Fabric runs of Weaver `d2d340130876b2cd4b8787c7de921a9700955d18` (`d2d34013`, the top of weaverstack PRs #295–#307, #313 and #316), run from a desktop with the Environment published from the same checkout with `--dev`. The estate was a disposable trial workspace, mirrored from another workspace's catalogue and Lakehouse, holding one Lakehouse and one Warehouse. The project added an `Exercise` schema to both items: generated CSV files and rows with rejects above and below the 5% threshold, duplicate keys, two Tables declaring `Fault tolerance: block`, readers of each, and a Test. Only the `Exercise` objects appear in these panels; panels whose content would name the trial project's own objects were not used, or were cut where noted.

Each panel's text is the run's terminal output, unchanged except for these substitutions, which are applied consistently:

- the trial workspace is shown as `Parcel Development`, and the workspace it was mirrored from as `Parcel Production`;
- the trial Lakehouse is shown as `Landing` and the trial Warehouse as `Operations`, wherever their names appear, including inside object identities;
- where a substitution changes a line's length before a right-aligned time, the padding before that time absorbs the difference, so the column stays where it was;
- workflow IDs are shown as `[workflow-id]` and local paths as `[local-path]`;
- the commands recorded in the [manifest](docs/assets/cli-captures/manifest.json) name the workspace configuration `workspace-development.yml`, and the claim-count query `claim_counts.sql`.

The runs were not in a PTY, so there were no colour controls or redraws: each `.ansi` file is the same text as its `.txt`. Two panels are cut at line boundaries, and the cut is marked by a bracketed line in the transcript, as other placeholders are:

- `203-fault-tolerant-load` omits the 598 per-object progress lines between the Spark wait and `Execute`;
- `206-health-detail` keeps the Load section's findings for the `Exercise` objects and omits the 404 lines after them: the rows for objects borrowed from the mirrored catalogue, and the Tests, Build, slowest-load and largest-change sections.

| Panel | Page | Evidence step |
| --- | --- | --- |
| `201-build-prune-dry-run` | `reference/cli.md` (Dry runs) | 71, build dry run pruning the reject and staging tables |
| `202-load-named-dry-run` | `reference/operation-behaviour/load.md` | 76, load dry run of two `--name` patterns |
| `203-fault-tolerant-load` | `estate/recovery/fault-tolerance.md` | 74, fault-tolerant load of the whole project |
| `204-stopped-load` | `estate/recovery/fault-tolerance.md` | 77, load without fault tolerance leaving a reader pending |
| `205-intolerant-reject` | `estate/recovery/partial-failures.md` | 75, one rejected row refusing a load without fault tolerance |
| `206-health-detail` | `reference/operation-behaviour/health.md` | 80, Health after those loads |
| `207-mirror-dry-run` | `reference/cli/mirror.md` | 02, mirror dry run of one Lakehouse from another workspace |
| `208-unbind-claims-before` | `reference/cli/unbind.md` | 90, `weaver execute tsql` claim counts before the unbind |
| `209-unbind-dry-run` | `reference/cli/unbind.md` | 91, unbind dry run |
| `210-unbind-claims-after` | `reference/cli/unbind.md` | 93, claim counts after the unbind (step 92) |
| `211-dashboard-dry-run` | `reference/cli/catalogue-dashboard.md` | 82, Catalogue Dashboard dry run over two catalogues |
| `212-dashboard-export` | `estate/catalogue-dashboard.md` | 84, Catalogue Dashboard export |

`201`, `202` and `208`–`210` were recorded again on 9 December on the Parcel estate; that pass is described below, and it supersedes their rows here.

Step 02 ran on the same stack before the final runtime publish; the mirror plan and dry-run frame source are unchanged from `1a136bae` to `d2d34013`, so its wording is the release's. Every other step ran on `d2d34013`.

Two `json` blocks on `reference/operation-behaviour/health.md` are findings copied from the same pass's `weaver health --json` (step 81), with the same substitutions. Inline quotations follow the same rule: the refusal and pruning messages on the Load reference come from steps 74 and 75, and the endpoint-wait note from step 73, the whole-project load dry run, whose object lists name the trial project's objects and so are not shown. The `Exercise.DuplicateKey` declaration on the fault-tolerance page is the project's own source file.

### Output not supported by a capture

No 0.12 run captured `initialise --dry-run`, `wipe --dry-run` or `load --reload --dry-run`. Their constructed examples were removed; the pages describe the frame in prose, checked against the source at `d2d34013`.

`load --reload --dry-run`, the Mirror and Wipe confirmations and the Wipe dry run are now shown by the 9 December panels below.

## 0.12.0 Parcel recapture, 9 December 2026

The Parcel walkthrough was followed again in reader order on Weaver 0.12.0, the `release/0.12.0` branch at `bce271d8ff05b0d4761b6a7320a900643bade209` (`bce271d8`), from an editable checkout with the Environment published from the same checkout with `--dev`. It ran from a desktop in a PTY 112 columns wide against a disposable trial workspace that also held another estate, so the Parcel catalogue Warehouse had its own name there.

Each panel's text is the run's terminal output, unchanged except for these substitutions:

- the trial workspace is shown as `Parcel Development`, and the catalogue Warehouse as `Catalogue`;
- where a substitution changes a line's length before a right-aligned time or a second column, the padding before it absorbs the difference, so the column stays where it was;
- local paths are shown as `[local-path]`.

Workflow IDs and bundle identities are shown as printed. The manifest's `command` is the command as run, with the same substitutions.

The pass replaced 93 manifest entries in two parts. The first replaced 73 on `bce271d8`: every panel of the Warehouse, Lakehouse, connected-items, operate, selective-runs, concurrency, recovery, Mirror and native-model pages, the Catalogue Dashboard deployment, and the reference panels `201-build-prune-dry-run`, `202-load-named-dry-run` and `208`–`210`. It left the two interactive Initialise panels (`10`, `42`), whose 0.12 output differs only by the trial workspace's names, and the 3 December recovery panels `203`–`205`.

While the pass ran, `release/0.12.0` was rebased onto `main` to take weaverstack PR #336, which orders a SQL document after the shortcuts and `_` views its query names. The branch then stood at `3baefdae`, whose `src` differs from `bce271d8` only by that fix. The second part ran on it and replaced 20 more: the Catalogue Dashboard export and every panel of the validation, shared-policy, custom-annotation, composition, from-TMDL and Report-environment pages that needs no shareable connection (`84`–`95b`, `100`–`103` and `117`). `117` ran from the Power BI project with the Parcel catalogue added to its configuration for that one Build and Test; the model was unbound from the catalogue afterwards. `101` and `103` ran in the same trial workspace with the production configuration's item names, `Parcel_Production` and `Parcel_Report_Production`, and show that workspace as `Parcel Production`. Both models then returned `Delivery Count` 2.

Entries not replaced keep the provenance recorded for them above.

What the steps between panels were:

- The portal steps were made through the Fabric and OneLake APIs: creating `ParcelSource`, `ParcelSourceArchive`, `Reporting`, `CatalogueDev` and `OperationsDev`, uploading the two CSV files, and replacing one and deleting the other before the changed Load.
- The SQL the pages run in a query editor was run with `weaver execute tsql`.
- The notebook cells that read `/lakehouse/default` were not run: a Livy session has no such mount. The Shortcut's files were listed through OneLake instead.
- `201-build-prune-dry-run` follows a fault-tolerant Load refused in both items by a duplicate key added to each source (two `P-1003` rows in `ParcelSource`, and a `P-1003.csv` holding two rows in `ParcelSourceArchive`). The duplicates were removed afterwards, and the next Build pruned the tables.
- `212-dashboard-export` exports the Dashboard just deployed, from the Parcel catalogue alone; the December panel it replaces was the two-catalogue estate's.
- `202-load-named-dry-run` names `Reference.Depot` and `Parcel\..*Events` in the Reporting branch's graph.
- `208`–`210` ran on the mirror: after the re-mirror, `Parcel.StatusEvent` was built, loaded and tested in `OperationsDev` as on the Mirror page, the claims were counted, `weaver unbind Warehouse/OperationsDev --yes` ran, and they were counted again.
- On `bce271d8` the first Build into the wiped `Operations` failed creating `Parcel.LiveStatus` with `Invalid object name '_.Bookmark'`, and the rerun the Recovery page gives succeeded. That was the ordering race PR #336 fixes. On `3baefdae` the replay below built the wiped `Operations` at the first attempt.

The guides write a `--name` value as the object's plain name, such as `Parcel.Events`. The panels that run one were recorded with that spelling, the same day and on the same estate. `118-reconcile-test` and `119-reconcile-discrepancy`, which this pass could not reach, were run in October as `--name 'Parcel[.]CurrentStatusReconciles'`; both spellings select the same Test, and the manifest keeps the command as run.

### Notebook outputs

The Notebook cells were regenerated from the pages against `3baefdae`; a file-mode Test cell now joins its `files` to the project folder, since a Notebook's working directory is not the project. The walkthrough was then followed again in reader order on the same estate, running each step's Notebook cells as Python on the desktop, with the trial workspace's names in place of the page's, and the CLI for the steps no cell covers. 63 cell outputs are 0.12 observations, normalised as the panels are, with private identifiers shown as `[item-id]`, `[bundle-id]` and `[run-id]`: 59 from that replay and the second part's Power BI runs, and four on cells whose example shares a panel with another, which take that cell's output.

Four outputs are older observations kept because 0.12 returns the same shape: the first Lakehouse Build (`45`), which the replay could not repeat once the estate had moved on, and the managed-source and reconciliation cells `113`, `120` and `119`. The managed-source Load cells (`114`, `121`) have no output: their October observations recorded a refresh failure the panels do not show.

### Not recaptured

The managed-source panels (`113`, `114`, `120`, `121`) and the Tests that reconcile a model with its Warehouse source (`118`, `119`) need a shareable cloud connection to the Warehouse's SQL endpoint, which the trial workspace does not have; they keep their October provenance. `114-managed-source-and-model-load` and `121-native-source-load` show a Load summary with the `0 blocked` line that 0.12 prints only when something is blocked. The same line is in three entries no page shows: `112b`, `116` and `121-workflow-verify`.
