# Troubleshooting and recovery

## Quick diagnosis

| Symptom | Check |
|---|---|
| `vee: not found` | Install directory on PATH; inspect `command -v vee` |
| Missing veels/veecat command | Install the complete command set, with companions on PATH |
| Formatter not found/fails | Use explicit `-f none` or `-f fold`; install/configure optional tools if desired |
| Unexpected `vee.html` alongside `index.html` | Missing `INDEX=index.html` config or inconsistent `-I` |
| Editor opens unexpectedly | Use `-b` for stdin or `-m` for message-only input |
| Command waits in batch mode | stdin has not reached EOF; redirect `/dev/null` for message-only jobs |
| Public files still inaccessible after `-U` | Check parent/store permissions; the store can be created before the requested umask is applied |
| Permission question in automation | Supply explicit appropriate `-U`/`-u` or configured umask |
| Menu works but text item fails | Verify phlogsrc, relative selectors, permissions, and server policy |
| vee-publish skips directories or phlogsrc | Update from an older development snapshot to v2.0; inspect transfer errors and the destination server's symlink policy in [Publishing and hosting](Publishing-and-Hosting) |
| Web index works but post fails | Host may omit/block `.vee/`; inspect deployed contents and post URL |
| Literal `$TITLE` in template | Templates are copied; use shell renderers for dynamic values |
| Hook seems to receive wrong data | `$1` is mode, not filename; hooks are not stdin filters |

Use `vee -D ...` for a shell trace when necessary. Traces can contain post text and paths; review before sharing logs.

## A failed publication

Read stderr and the exit status. Existing output may remain while a new raw post or another output has already been saved. Inspect the raw sources and selected indexes before retrying. A blind retry of a new-post command can create a second post rather than complete the first.

When DRAFT exists at failure, vee attempts to save it under `DIR/.vee-recovery/draft.EPOCH.PID` and prints the path. The directory is private (0700), and saved files are set to 0600. Inspect the file before republishing: a draft from new-post input is body text, while a rebuild draft can contain a complete raw post. Refeeding a complete raw file as a new body would duplicate its metadata header.

For a confirmed body-only recovered draft, use the actual recovery pathname printed by vee:

```sh
vee -b -U -f none -t 'Recovered entry' < .vee/.vee-recovery/draft.EPOCH.PID
```

That is a pathname pattern to replace, not a literal filename expected to exist. Do not publish recovery contents until checked. If source already exists and only formatting failed, rebuild the existing post instead of making a duplicate.

## Editor failures

New-post draft text can be recovered as above. Editing an existing post uses a separate staged `work/edit.raw`; if the editor fails, the stored raw source is not replaced. Cleanup does not promise to preserve every intermediate editor scratch file. Save useful work yourself before exiting a failing editor, and keep source backups. A successful editor exit followed by a formatter failure can leave the new raw source with the old rendered output; fix and reformat.

## Stale locks

The lock path is `.vee/.vee.lock` unless DIR differs. First establish whether a vee/editor/hook process is still active for that blog. The directory name itself does not contain a reliable live-process record. Never remove the lock merely because another command cannot proceed.

If no relevant process is active after a crash/SIGKILL, inspect `work/`, copy useful drafts somewhere safe, and then remove the stale lock directory. The next run can acquire a new lock. Automatic deletion of unknown locks is intentionally not a feature.

If recovery saving itself fails, vee leaves the working directory and lock and prints a recovery message. Correct the underlying disk/permissions problem before clearing it.

## Recover an HTML index

Prefer a known-good backup when available. Otherwise:

```sh
vee-rebuild > recovered-index.html
```

Inspect it alongside the raw post listing. It cannot reconstruct summaries, arbitrary hand-edited HTML, or a custom index. Its output has a simpler layout without the default numeric sort markers, so treat it as recovery material, not a drop-in promise for future default appends. See [Companion tools](Companion-Tools).

To regenerate missing post files use `vee -R` with the intended mode/formatter. Rebuilding sources does not restore purged raw data; use backups for that.

## Gopher-specific recovery

With raw and generated text in place, `vee -G -R` (or `-g -R` for both outputs) regenerates the map. Manual menu additions are overwritten. The map includes only raw posts with matching Gopher output. Existing phlogsrc is not automatically corrected if it points somewhere wrong.

The stored date's text fields drive displayed map dates. Locale-specific stored date strings can produce surprising dates because the parser expects the conventional layout. For consistent automated generation, set `LC_ALL=C` deliberately; vee itself does not impose it on real users.

## Backups and upgrades

Back up the complete blog root while no writer is active. Preserve hidden raw/config files and symlinks, not just visible HTML. Installing a newer command set does not migrate posts or require a schema upgrade, but changing DIR/extensions/templates can alter link behavior. Test against a copy before bulk rebuilding valuable older content.

## Known boundaries

POSIX shell plus the tested Unix userlands is the target; pre-POSIX Bourne shells are not promised. Filenames with newlines/tabs, arbitrary binary posts, full-site transactions, automatic SIGKILL cleanup, automatic server provisioning, and automatic remote deletion are outside current guarantees. Runtime shell pipelines also do not provide a universal upstream-error propagation guarantee.
