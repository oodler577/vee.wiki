# File format and internals

## Publication layout

| Path | Role |
|---|---|
| `.veerc` | Optional blog-local trusted shell configuration |
| `.vee/` | Default raw/generated post store |
| `vee.html` or configured INDEX | HTML index |
| `gophermap` or configured GOPHERMAP | Generated Gopher menu |
| `phlogsrc` | Link to the post store for Gopher selectors |
| `vee-top.tpl`, `vee-bottom.tpl` | Optional literal HTML templates |
| `vee-custom.sh` | Optional sourced formatter/renderer functions |
| `vee-pre`, `vee-post` | Optional executable hooks |
| `.vee/.vee.lock/work/` | In-progress operation's working files |
| `.vee/.vee-recovery/` | Preserved failed drafts |

DIR can change the store path. The lock and recovery directory follow DIR. phlogsrc remains the generated selector link name. Hidden source/config/working paths have different purposes: don't treat every hidden file as either disposable or private by default.

## Raw metadata

The raw format is plain text with a six-line header:

| Line | Contents |
|---|---|
| 1 | Stored date string |
| 2 | Blank |
| 3 | Title |
| 4 | Blank |
| 5 | `--` |
| 6 | Blank |
| 7 onward | Body |

```text
Sat Nov 14 12:00:00 UTC 2026

An example title

--

The post body starts here.
```

The body may lack a final newline. veecat's body extraction starts at line 7. Editing a raw source means preserving this layout. Summary is not a raw-header field. There is no YAML front matter, category field, or persistent numeric post ID in the header.

## Filenames and ordering

A default basename combines epoch seconds, process ID, and a wall-clock timestamp:

```text
EPOCH.PID.YYYY-MM-DDTHH:MM:SS.raw
EPOCH.PID.YYYY-MM-DDTHH:MM:SS.html
EPOCH.PID.YYYY-MM-DDTHH:MM:SS.txt
```

The extensions depend on configuration. veels sorts by the numeric epoch prefix and uses remaining sort ordering to resolve ties. Do not rely on creation-time or same-second submission order as a separate stable identifier. Numbered listings are computed views, not stored IDs.

Avoid renaming files independently of their generated counterparts and index links. If importing older files, preserve the raw-header layout and use predictable timestamp-prefixed names. Arbitrary files copied into DIR are not guaranteed to behave as posts.

## New-post sequence

1. Parse options and select the root; source config and reapply explicit supported settings.
2. Validate modes/extensions/paths, acquire the per-store lock, and establish WORK/DRAFT.
3. Load custom functions, choose the operation and formatter, and collect the body.
4. Initialize missing indexes, select/generate the title, and run the editor if applicable.
5. For each enabled mode: call its pre-hook, create raw source if needed, stage/render output, replace that output, call its post-hook.
6. Update the HTML index and/or regenerate the Gopher map.
7. Clean up the working directory and release the lock.

Maintenance paths can exit before new-post setup and do not follow every new-post step. See the [hook contracts](Hooks-and-Extensions).

## HTML index records

The default index stores epoch ordering keys inside comments delimited with semicolons. A normal link record resembles:

```html
<!-- ;EPOCH; -->MM/DD/YYYY:<a href="./.vee/BASENAME.html"> Title</a>
```

Fixed header/footer records use special large/small keys. SUMMARY is an extra record with a key one less than the entry's epoch. The whole index is numerically sorted when appending a new post. It is not a general free-form document model; maintain the markers when editing its structure.

`vee-rebuild` emits a simpler human-readable HTML recovery page rather than this full sorting skeleton. It is intentionally not a lossless reconstruction of custom index state.

## Concurrency and failure boundaries

`mkdir` acquires DIR/.vee.lock; a competing vee operation fails instead of waiting. Catchable HUP/INT/TERM signals and normal exits run cleanup. SIGKILL or a machine crash can leave the lock/work files.

Writes are staged per file. There is no transaction spanning source, HTML, text, both indexes, and arbitrary hooks. Some work can complete before a later step fails. Extension code must write to supplied staged paths rather than bypassing that protection. Failed DRAFT content is saved when possible; a failure to save recovery data leaves the workspace/lock for inspection.

See [Troubleshooting and recovery](Troubleshooting-and-Recovery).
