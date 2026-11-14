# Command-line reference

```sh
vee -h
vee -v
```

Options are case-sensitive. Put all options before any remaining positional text; vee does not offer positional post-body arguments or long-option aliases. Quote titles, summaries, and paths. `-d` requires an existing publication root. Positive post numbers count from newest first.

## Content and execution

| Option | Argument | Behavior |
|---|---|---|
| `-b` | None | Disable editor; append stdin to the draft until EOF |
| `-m` | Message | Write message plus newline; disable editor |
| `-t` | Title | Single-line post title; no tabs |
| `-s` | Summary | HTML index summary below the new link; author-controlled markup |
| `-d` | Directory | Change to the publication root before reading local config |
| `-D` | None | Enable shell tracing (`set -x`) |
| `-h` | None | Print help and exit |
| `-v` | None | Print version and exit |

Debug tracing can expose content and paths in logs. It is for diagnosis, not normal cron logging. `-h`/`-v` exit during initial option parsing and are not publication operations.

## Formats and destinations

| Option | Argument | Behavior |
|---|---|---|
| `-f` | `default`, `groff`, `fmt`, `fold`, `none`, or custom name | Select formatting function |
| `-c` | Nonnegative integer | fmt/fold width; 0 selects literal output for those functions |
| `-g` | None | Update HTML and Gopher output |
| `-G` | None | Update Gopher output only |
| `-i` | Filename | Set HTML index path |
| `-I` | None | Equivalent to choosing `index.html` |
| `-T` | File | Literal HTML top template |
| `-B` | File | Literal HTML bottom template |

`-c` is implemented for both fmt and fold, not just fold as historical help suggests. It does not change the groff function's command line. `FORMAT` and `GOPHER_FORMAT` in config control extensions; `-f` does not.

Mode flags choose output to generate; they do not remove existing output of another type. Explicit mode/index options override corresponding `.veerc` choices. There is no dedicated CLI flag to force HTML-only against a `GOPHERMODE=1`/`2` config; change that config or use another publication root/configuration.

## Existing posts

| Option | Argument | Behavior |
|---|---|---|
| `-n` | None | Numbered newest-first listing |
| `-o` | None | Numbered oldest-first listing |
| `-l` | None | Edit and regenerate newest post |
| `-L` | Positive integer | Edit and regenerate Nth newest post |
| `-r` | Positive integer | Regenerate Nth newest post |
| `-R` | None | Regenerate all raw posts |
| `-p` | None | Preview raw posts absent from selected index |
| `-P` | None | Permanently purge the preview's orphan category |

Listing reads raw metadata. Action combinations are not a general command pipeline: choose one management action per invocation. Listing exits before normal formatting, purge, and editor processing. Purge exits before edit/rebuild; single-post operations take priority over an all-post rebuild. Use separate commands for an unambiguous workflow.

## Permissions and hooks

| Option | Argument | Behavior |
|---|---|---|
| `-u` | Octal umask | Apply that mask during the operation |
| `-U` | None | Apply umask `0022` |
| `-x` | Executable path | Override pre-format hook path |

The hook path must be executable for it to be called. Nonexistent/non-executable hooks are ignored. There is no current `-X` post-hook option; configure POSTFORMAT_HOOK instead.

## Examples

```sh
vee -U -I -f none -t 'First entry' -m 'Hello.'
printf 'Body from stdin.\n' | vee -b -U -G -f fold -c 67 -t 'Phlog'
vee -d "$HOME/sites/my-vee" -I -g -l -U
vee -d "$HOME/sites/my-vee" -I -g -R -U -f none
```

Use [Managing posts](Managing-Posts) for destructive operations and [Companion tools](Companion-Tools) for the other five commands' complete option tables.
