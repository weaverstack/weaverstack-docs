# Control concurrency

Independent branches in a dependency graph can run at the same time, sharing your workspace's Fabric compute and service limits. `--concurrency` caps how many nodes Weaver schedules at once for a single run, leaving the configured defaults in `workspace-config.yml` untouched.

## Limit one run

Using the Landing and Operations project from [selective runs](selective-runs/index.md) with `workspace-development.yml`, cap a Landing Load at two nodes at a time:

```bash
weaver load Lakehouse/Landing --concurrency 2 --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "64-concurrency-two-load", "title": "Load · invocation capped at two nodes"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · invocation capped at two nodes">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.3s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  32.2s
→   Load Lakehouse/Landing/Files/Parcel.Events
→   Load Lakehouse/Landing/Files/Parcel.StatusFiles
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.Events  (read 1, +0 ~0 -0 !0)                                      2.1s</span>
→   Load Lakehouse/Landing/Tables/Parcel.Event
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Files/Parcel.StatusFiles  (read 1, +0 ~0 -0 !0)                                 2.2s</span>
→   Load Lakehouse/Landing/Tables/Parcel.LiveStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.LiveStatus  (read 0, +0 ~0 -0 !0)                                 0.1s</span>
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.Event  (read 3, +0 ~0 -0 !0)                                     14.1s</span>
→   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus
<span class="terminal-status-green">✓   Load Lakehouse/Landing/Tables/Parcel.CurrentStatus  (read 2, +0 ~0 -0 !0)                              7.6s</span>
  Execute                                                                                                 23.4s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Load                                                                                                    1m07s</span>

<span class="terminal-status-green">load succeeded: Lakehouse/Landing</span>

Load summary
<span class="terminal-status-green">    5 succeeded</span>
    0 failed
  Rows
    read                   5
    inserted               0
    updated                0
    deleted                0
    rejected               0
  Files
    read                   2
    inserted               0
    updated                0
    deleted                0
    rejected               0

  Workflow: 66583bce101b436a8de51c6641a6bd1c
</code></pre>
</figure>
<!-- /cli-capture -->

The two independent Folders ran together while each Table still waited for its upstream Folder.

Build and Test accept the same `--concurrency` option:

```bash
weaver build --item Lakehouse/Landing --concurrency 2 --workspace-config workspace-development.yml
weaver test Lakehouse/Landing --concurrency 2 --workspace-config workspace-development.yml
```

<!-- cli-capture: {"id": "66-concurrency-two-test", "title": "Test · two independent validations"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Test · two independent validations">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Test

  Read catalogue                                                                                           4.0s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Lakehouse/Landing

  Build run graph                                                                                          0.0s
  Wait for Spark session                                                                                  35.0s
→   Test Lakehouse/Landing/Parcel.CurrentStatusMatches
→   Test Lakehouse/Landing/Parcel.EventStatusIsKnown
<span class="terminal-status-green">✓   Test Lakehouse/Landing/Parcel.EventStatusIsKnown                                                      12.3s</span>
<span class="terminal-status-green">✓   Test Lakehouse/Landing/Parcel.CurrentStatusMatches                                                    15.1s</span>
  Execute                                                                                                 12.7s
  Record what the run did                                                                                  0.0s
<span class="terminal-status-green">✓ Test                                                                                                    1m03s</span>

<span class="terminal-status-green">test passed</span>

Test summary
<span class="terminal-status-green">    2 passed</span>
    0 failed
  Workflow: ffa7f5db72bf4332a1e603376a505c95
</code></pre>
</figure>
<!-- /cli-capture -->

Both validations started in parallel. The cap applies across the whole command rather than per item: with two Warehouses and `--concurrency 2`, at most two nodes run at once across both Warehouses. Dependencies and per-resource limits can keep actual concurrency lower.

`--concurrency` only limits how many nodes Weaver schedules at once; it does not change your Fabric Spark capacity, cluster size or individual HTTP calls inside a node. Omit it to use your configured defaults.

## Use the same cap in Python

```python
import weaver

result = weaver.build(
    '.',
    items='Lakehouse/Landing=Lakehouse/Landing',
    workspace='Parcel Development',
    catalogue='Warehouse/Catalogue',
    concurrency=2,
)
if not result.succeeded:
    raise RuntimeError(result.errors)
result.report()
```

In a Fabric notebook, pass the project folder and let Weaver pick up the notebook context, or reuse an existing Session:

```python
import weaver

report = weaver.load(
    'Lakehouse/Landing',
    workspace='Parcel Development',
    catalogue='Warehouse/Catalogue',
    concurrency=2,
)
if not report.succeeded:
    raise RuntimeError('Inspect the failed nodes in the Load report')
report.report()
```

File-mode Tests run serially by default; passing `concurrency` lets them run in parallel within your resource limits. The cap limits how many validations run at once (not individual DAX queries inside a single validation).

## Persistent resource limits { #tune-persistent-resource-limits-only-when-needed }

Build and run limits are configured separately under `execution` in `workspace-config.yml`. Below are the built-in defaults — you only need to add keys you want to override:

```yaml
execution:
  build:
    warehouse_concurrency: 4
    spark_concurrency: 4
    onelake_concurrency: 8
    shortcut_concurrency: 2
  run:
    spark_concurrency: 4
    warehouse_concurrency: 4
```

`warehouse_concurrency` applies per Warehouse. Spark run lanes share one Spark application (using separate Spark sessions) rather than provisioning a new cluster per table. Build's other limits govern OneLake storage and shortcut calls. If you also pass `--concurrency`, it acts as an overall ceiling on top of these per-resource limits.

See [workspace configuration](../reference/configuration-files/workspace-config.md) for the exact keys and precedence rules.

## Measure before increasing a limit

Raising a limit only speeds up a run when independent nodes are actually waiting for a slot — a single linear dependency chain still runs one step at a time.

Change one setting at a time and check wait times, failures and Fabric capacity throttling to see whether higher concurrency actually helped. For context, the F64 benchmark used 24 Spark lanes and 12 per Warehouse, which was tuned for that specific workload and capacity rather than general defaults.

## Related tasks

- [Investigate performance and scale](performance.md).
- [Run part of an estate](selective-runs/index.md).
- [Look up Build, Load and Test options](../reference/cli.md).
