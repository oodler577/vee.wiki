# Companion tools

Install all six commands together. They are ordinary shell programs and are useful in pipelines as well as internally. Unless specified otherwise, run them from the blog root. Their `-d` options do **not** all mean the same thing.

## veels: list post paths

Default output is one raw pathname per line, newest first, ordered by the numeric timestamp prefix of the basename. An existing empty post store produces no paths.

| Option | Meaning |
|---|---|
| `-d DIRECTORY` | Post-store directory, default `.vee`; does not change the blog root |
| `-e EXTENSION` | Match this extension, default `raw` |
| `-r` | Oldest first |
| `-x` | Strip the final extension from emitted paths |
| `-l` | Show long ls output with default `-lat` options |
| `-L 'OPTIONS'` | Pass a whitespace-separated ls option list |
| `-h` | Help |

```sh
veels
veels -r -x
veels -d .vee -e txt
veels -l
```

The `-l`/`-L` modes are for inspection; use plain pathname output as veecat input. If raw files use a nondefault extension, supply `-e` explicitly. `-d` still reads config from the current blog root before selecting its post store.

## veefind: recursive paths

| Option | Meaning |
|---|---|
| `-d DIRECTORY` | Change to this blog root |
| `-M DEPTH` | Maximum path-component depth below DIR, default 1 |
| `-F 'EXPRESSION'` | Additional whitespace-separated find expression |
| `-r` | Oldest first |
| `-x` | Strip final extension |
| `-h` | Help |

```sh
veefind
veefind -M 2
veefind -d "$HOME/sites/my-vee" -M 3 -r
```

Depth 1 selects files directly inside the post store; depth 2 includes one directory level beneath it. It filters depth without relying on non-POSIX `find -maxdepth`. EXT defaults to raw and can be set in config; there is no `-e` flag here. Core vee management does not automatically traverse nested directories just because veefind can list them.

`-F` is an advanced find-expression interface, not a shell command or shell-quoted argument parser. Expressions/actions can affect output or files. Use it only when you understand the local find implementation; avoid side-effecting actions for ordinary post listings.

## veecat: metadata and body

veecat takes **filenames on stdin**, one per line. It does not take the post's contents on stdin and does not accept a pathname as a positional file argument.

| Option | Output |
|---|---|
| `-t` | Title from line 3 |
| `-d` | Stored date from line 1 |
| `-b` | Body beginning at line 7 |
| `-a` | Entire raw file |

```sh
veels | veecat -t
veels | veecat -d
veels | veecat -b
printf '%s\n' '.vee/EXAMPLE.raw' | veecat -a
```

Missing/non-file paths are skipped. No selection flags means no field output. `-tdb` together is equivalent to `-a`. Other multi-field combinations emit title, date, body in that fixed order, not option order. Multiple files' outputs are concatenated without an extra record delimiter; use a shell read loop if you need record boundaries. `-b`/`-a` preserve an unterminated body/file. There is no help flag.

## vee-rebuild: basic HTML index recovery

```sh
vee-rebuild > recovered-index.html
vee-rebuild -d "$HOME/sites/my-vee" > recovered-index.html
```

Only `-d BLOG-ROOT` and `-h` are supported. It reads local config, uses veels/veecat, and writes a basic HTML page to stdout. It does not overwrite INDEX itself, generate missing post pages, reconstruct summaries, or reproduce a custom layout. Dates are printed from raw metadata rather than reparsed with platform-specific date flags.

Inspect the recovered file before using it. Its simpler markup lacks the default index's numeric sort markers, so subsequent ordinary sorted appends are not a supported way to preserve that recovery layout unchanged. For ongoing use, restore a backed-up default index, deliberately adapt the recovered entries into a valid default skeleton, or supply a tested custom index updater.

## vee-publish: optional upload

| Option | Meaning |
|---|---|
| `-s DESTINATION` | rsync/SSH destination, required unless provided in helper config |
| `-v` | Print source/destination information |
| `-h` | Help |

It reads `~/.veerc`, or the file selected by `VEE_PUBLISH_CONFIG`. In that helper config, DIR is the **whole publication root**, not `.vee`. Its source is the complete root. It excludes `.veerc`, `.git/`, `.vee.lock/`, and `.vee-recovery/`, and uses rsync over SSH. **Current 2.0 limitation:** its flag set omits recursive transfer (`-r`) as well as symlink preservation (`-l`). With a directory source it cannot be relied on to deploy a complete blog. Use the direct rsync recipe on [Publishing and hosting](Publishing-and-Hosting) for a working full-directory deployment.

It does not use rsync `--delete`; removing a local post does not automatically delete a previously uploaded remote file. Review remote cleanup separately. It also does not preserve symlinks because `-l` is not selected; do not assume `phlogsrc` is transferred correctly by the helper. Verify/create the required Gopher link on the destination. See [Publishing and hosting](Publishing-and-Hosting) for details and a direct rsync alternative.

All tools use line-oriented paths. Spaces are supported in normal pathname modes; newline/tab-containing filenames are outside the interface's guarantees.
