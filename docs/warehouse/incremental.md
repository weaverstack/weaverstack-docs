# Incremental load via bookmarks

A keyed incremental Table can apply new rows, changed values and cancellations while its definition stays installed. Your SQL returns the candidate rows and delete keys; Weaver generates the target merge and records the consumer's progress.

The example extends the [first Warehouse project](first-project.md) and [its validations](tests.md) with a new `Parcel.LiveStatus` Table over changing external records. It uses the same Operations item, configuration and catalogue; StatusEvent and the CurrentStatus View remain unchanged.

## Keep the changing source separate

The changing records live in a Warehouse that Weaver does not manage. In the Fabric portal, create a Warehouse called **ParcelSource** in the same workspace (**New item** → **Warehouse**). Do not add it to `targets` in `workspace-config.yml`: Build owns its targets and removes objects you did not declare there.

Point Operations at that source with a physical Shortcut. Create `Warehouse/Operations/shortcuts.yml`, or add the `physical` section if the file already exists:

```yaml title="Warehouse/Operations/shortcuts.yml"
physical:
  "Warehouse/Operations/Source.Parcel": "Warehouse/ParcelSource/Source.Parcel"
```

Build installs `[Source].[Parcel]` as a local View without taking ownership of the physical source. Warehouse physical Shortcuts must stay in the configured workspace; see the [Shortcut reference](../reference/weaver-documents/shortcut.md) for the supported target forms.

Open a **New SQL query** on ParcelSource and create the source table:

```sql
if schema_id(N'Source') is null
    exec(N'create schema [Source]');

if object_id(N'[Source].[Parcel]', N'U') is null
begin
    create table [Source].[Parcel] (
        [Parcel ID] varchar(20) not null,
        [Status] varchar(30) not null,
        [Depot] varchar(30) not null,
        [Row update datetime] datetime2(6) not null
    );
end;
```

Seed it in the same query editor. The `delete` clears any earlier rows, so the script can be rerun:

```sql
delete from [Source].[Parcel];

insert into [Source].[Parcel] (
    [Parcel ID],
    [Status],
    [Depot],
    [Row update datetime]
)
values
    ('P-1001', 'In transit', 'Central', sysutcdatetime()),
    ('P-1002', 'Delivered', 'South', sysutcdatetime());
```

Verify the source before Build:

```sql
select [Parcel ID], [Status], [Depot], [Row update datetime]
from [Source].[Parcel]
order by [Parcel ID];
```

It should return `P-1001` as `In transit` at `Central` and `P-1002` as `Delivered` at `South`. If the source table is missing or unreadable, fix that first rather than treating it as empty data. These setup scripts live outside `Warehouse/Operations`; Weaver does not install them.

## Let the consumer ask for its own changes

Weaver keeps each consumer's bookmark in the catalogue's `_.Bookmark` table, and every installed Warehouse sees it as a view. The Table reads its own bookmark with a normal query:

```sql
-- This Table's bookmark: when its last clean Load began.
select [Bookmark datetime]
from [_].[Bookmark]
where [Item type] = N'Warehouse'
  and [Item name] = N'Operations'
  and [Schema name] = N'Parcel'
  and [Object name] = N'LiveStatus';
```

The value is the UTC instant immediately before this Table's last clean Load began; before the first one it defaults to `1900-01-01`. Filtering the source on that timestamp is the whole incremental read: each Load asks only for rows updated since then. Here is the complete `Warehouse/Operations/Parcel.LiveStatus.sql`:

```sql
/*
Table ID: Parcel.LiveStatus

Description: Current state of active parcels.

Lineage: Parcel records supplied through the physical Source.Parcel Shortcut.

Primary key: Parcel ID

Incremental: true

Dependencies: []

Schema:
  Parcel ID: varchar(20)
  Status: varchar(30)
  Depot: varchar(30)
*/
-- Bookmark: when this Table's last clean Load began, read from the catalogue.
declare @bookmark_datetime datetime2(6);
set @bookmark_datetime = coalesce(
    (
        select [Bookmark datetime]
        from [_].[Bookmark]
        where [Item type] = N'Warehouse'
          and [Item name] = N'Operations'
          and [Schema name] = N'Parcel'
          and [Object name] = N'LiveStatus'
    ),
    cast('1900-01-01' as datetime2(6))  -- initial boundary: no clean Load yet
);

-- Rows to insert or update
select [Parcel ID]
     , [Status]
     , [Depot]
from [Source].[Parcel]
where [Row update datetime] > @bookmark_datetime  -- audit datetime after the bookmark
  and [Status] <> 'Cancelled';

-- Keys to delete
select [Parcel ID]
from [Source].[Parcel]
where [Row update datetime] > @bookmark_datetime  -- audit datetime after the bookmark
  and [Status] = 'Cancelled';
```

The first result set supplies every business column for rows to insert or update. The second supplies primary keys to delete. Leaving a row out of the first result set leaves it untouched in the target Table; it does not delete it.

The bookmark belongs to `Warehouse/Operations/Parcel.LiveStatus`. The source's `[Row update datetime]` records when a source row changed; the catalogue's `[Bookmark datetime]` records how far this Table has caught up. On the first run, the `1900-01-01` fallback pulls all source rows; later Loads only read rows changed since the previous clean run.

`Dependencies: []` is required because T-SQL inference would otherwise look for `[Source].[Parcel]` as a managed object in Operations, and Check would reject it. Your account still needs read access to `ParcelSource`.

## Establish the first successful boundary

Check and install once:

```bash
weaver check
weaver build --item Warehouse/Operations
```

After Build, open a **SQL query connected to Operations** and verify the installed Shortcut:

```sql
select [Parcel ID], [Status], [Depot], [Row update datetime]
from [Source].[Parcel]
order by [Parcel ID];
```

Both seeded rows should be visible. Back at the project root, preview the Load. `--dry-run` resolves what would run, in order, without reading or writing data:

```bash
weaver load Warehouse/Operations --dry-run
```

<!-- cli-capture: {"id": "32-incremental-preview", "title": "Load preview · both Operations Tables"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load preview · both Operations Tables">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load (dry run)

  Read catalogue                                                                                           3.6s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                                                          0.0s
  Plan the run                                                                                             0.0s
<span class="terminal-status-green">✓ Load (dry run)                                                                                           3.6s</span>

Load plan (dry run) — Workspace Parcel Development

Warehouse/Operations → Operations
  Load
    2 tables
      Parcel.LiveStatus
      Parcel.StatusEvent

Totals
  Load      2

Run weaver load without --dry-run to apply this plan.
Nothing was changed.
--json gives every action.
</code></pre>
</figure>
<!-- /cli-capture -->

Then load:

```bash
weaver load Warehouse/Operations
```

<!-- cli-capture: {"id": "33-incremental-first-load", "title": "Load · establish the incremental Table"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · establish the incremental Table">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.3s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                                                          0.0s
→   Load Warehouse/Operations/Parcel.LiveStatus
→   Load Warehouse/Operations/Parcel.StatusEvent
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.LiveStatus  (read 2, +2 ~0 -0 !0)                                     4.1s</span>
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.StatusEvent  (read 3, +0 ~0 -0 !0)                                    4.1s</span>
  Execute                                                                                                  4.2s
  Record what the run did                                                                                  1.1s
<span class="terminal-status-green">✓ Load                                                                                                     8.5s</span>

<span class="terminal-status-green">load succeeded: Warehouse/Operations</span>

Load summary
<span class="terminal-status-green">    2 succeeded</span>
    0 failed
  Rows
    read                   5
    inserted               2
    updated                0
    deleted                0
    rejected               0

  Workflow: 0d9e5913f417408d9804c0337becff16
</code></pre>
</figure>
<!-- /cli-capture -->

In **Operations**, inspect the target:

```sql
select [Parcel ID], [Status], [Depot]
from [Parcel].[LiveStatus]
order by [Parcel ID];
```

It should contain the two seeded parcels. A clean Load sets the bookmark to the UTC instant immediately before that Load began. In a **SQL query connected to Catalogue**, record that boundary:

```sql
-- This Table's bookmark: when its last clean Load began.
select [Bookmark datetime]
from [_].[Bookmark]
where [Item type] = N'Warehouse'
  and [Item name] = N'Operations'
  and [Schema name] = N'Parcel'
  and [Object name] = N'LiveStatus';
```

## Change the data, not the definition

In **ParcelSource**, change the source rows:

```sql
update [Source].[Parcel]
set [Status] = 'Delivered',
    [Row update datetime] = sysutcdatetime()
where [Parcel ID] = 'P-1001';

update [Source].[Parcel]
set [Status] = 'Cancelled',
    [Row update datetime] = sysutcdatetime()
where [Parcel ID] = 'P-1002';
```

Read the source again with the earlier source query. Both update datetimes must be later than the bookmark you recorded. Return to the project root and Load **without Build**:

```bash
weaver load Warehouse/Operations --dry-run
weaver load Warehouse/Operations
```

<!-- cli-capture: {"id": "35-incremental-changed-load", "title": "Load · source update and cancellation"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · source update and cancellation">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.2s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                                                          0.0s
→   Load Warehouse/Operations/Parcel.LiveStatus
→   Load Warehouse/Operations/Parcel.StatusEvent
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.StatusEvent  (read 3, +0 ~0 -0 !0)                                    3.8s</span>
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.LiveStatus  (read 1, +0 ~1 -1 !0)                                     5.4s</span>
  Execute                                                                                                  5.6s
  Record what the run did                                                                                  0.5s
<span class="terminal-status-green">✓ Load                                                                                                     9.3s</span>

<span class="terminal-status-green">load succeeded: Warehouse/Operations</span>

Load summary
<span class="terminal-status-green">    2 succeeded</span>
    0 failed
  Rows
    read                   4
    inserted               0
    updated                1
    deleted                1
    rejected               0

  Workflow: 0aaadeb555384e0a824001d89444801a
</code></pre>
</figure>
<!-- /cli-capture -->

The `P-1001` candidate updates the target to `Delivered`. The source update that marks `P-1002` as `Cancelled` produces a target delete key: a source update need not become a target update. In `Operations`, the target query should now return:

| Parcel ID | Status | Depot |
| --- | --- | --- |
| P-1001 | Delivered | Central |

`ParcelSource` should still retain `P-1002` as `Cancelled`. Read the catalogue query again: the consumer bookmark should be later than its first boundary. Without changing the source, run one more Load:

```bash
weaver load Warehouse/Operations
```

<!-- cli-capture: {"id": "36-incremental-noop-load", "title": "Load · no new incremental changes"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Load · no new incremental changes">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Load

  Read catalogue                                                                                           3.4s

Workspace  Parcel Development
Catalogue  Warehouse/Catalogue
Targets
  Warehouse/Operations

  Build run graph                                                                                          0.0s
→   Load Warehouse/Operations/Parcel.LiveStatus
→   Load Warehouse/Operations/Parcel.StatusEvent
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.LiveStatus  (read 0, +0 ~0 -0 !0)                                     1.9s</span>
<span class="terminal-status-green">✓   Load Warehouse/Operations/Parcel.StatusEvent  (read 3, +0 ~0 -0 !0)                                    4.2s</span>
  Execute                                                                                                  4.3s
  Record what the run did                                                                                  0.6s
<span class="terminal-status-green">✓ Load                                                                                                     8.2s</span>

<span class="terminal-status-green">load succeeded: Warehouse/Operations</span>

Load summary
<span class="terminal-status-green">    2 succeeded</span>
    0 failed
  Rows
    read                   3
    inserted               0
    updated                0
    deleted                0
    rejected               0

  Workflow: e7bf025151804403a1769626c18ccab8
</code></pre>
</figure>
<!-- /cli-capture -->

LiveStatus reads no new candidates; the original StatusEvent still reads its three constant rows. The item summary therefore shows three rows read but no inserts, updates or deletes. The empty incremental window leaves the target unchanged and advances the bookmark again. Failed, rejected, blocked and static-skip outcomes do not advance it.

A hard source deletion leaves no row for either SELECT. To propagate it, retain change evidence such as tombstones, an audit table or CDC until the consumer reads it. This simple timestamp predicate also assumes a compatible UTC time basis and source change visibility; it is not a universal change-capture query.

## Keep Build separate from a data-only run

When only source rows change, you just run Load. When you edit a Weaver SQL file, run Check and Build to install the change; Build resets the bookmark for each rebuilt Table so the next Load reads all available history. A Table protected with `Prohibit rebuild` or `--no-rebuild` keeps its rows and bookmark while its new definition is applied, so its next Load continues from the same boundary.

See [Incremental loading](../reference/incremental-loading.md#return-contract) for result forms and change-tracking patterns, [Load behaviour](../reference/operation-behaviour/load.md) for bookmark, reload and failure rules, and [Protecting data](../lakehouse/protecting-data.md) for deciding which data should stay outside a managed target.
