# Hooks and extensions

There are two distinct interfaces: executable hooks for side effects/checks, and sourced shell functions for rendering or deeper changes. They are not interchangeable.

## Executable pre/post hooks

| Setting | Default | CLI override |
|---|---|---|
| `PREFORMAT_HOOK` | `./vee-pre` | `-x PATH` |
| `POSTFORMAT_HOOK` | `./vee-post` | Config only |

A hook is called only if its path is executable. It runs with the blog root as its working directory and receives **one argument**, either `html` or `gopher`. It does not receive a post filename or formatter name. vee's internal variables are not automatically exported to the hook's environment.

Pre-hooks run before raw creation/rendering for that output. Post-hooks run after that output file replaces its staged version, but **before** a new post's HTML index/Gopher map update. During a combined publication the order is:

1. Pre-hook `html`.
2. HTML output generation and replacement.
3. Post-hook `html`.
4. Pre-hook `gopher`.
5. Gopher output generation and replacement.
6. Post-hook `gopher`.
7. Index/map updates for the new post.

Reformatting also invokes hooks per post/output. Listing, purge previews, and help do not run them. There is no separate after-index hook. For complete-site deployment, run your upload wrapper after vee exits successfully.

## Example: record formatting events

Create `vee-post` in the blog root:

```sh
#!/bin/sh
set -eu
case ${1:-} in html|gopher) ;; *) exit 1;; esac
log_dir=$HOME/.local/state/vee
mkdir -p "$log_dir"
printf '%s\t%s\t%s\n' "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" "$1" "$(pwd)" >> "$log_dir/events.log"
```

Then make it executable:

```sh
chmod 755 vee-post
```

This records per-output events, not a guarantee that a later index update succeeded. For a combined blog it produces two records per post. Another executable can be configured with `POSTFORMAT_HOOK=./my-post-hook` in `.veerc`.

A nonzero hook status stops publication and returns failure. A post-hook failure can occur after its output has already changed. See [Recovery](Troubleshooting-and-Recovery).

## Hooks are not stream filters

vee does not pipe the raw post into hooks, capture their stdout as transformed text, or pass the raw pathname as `$1`. Do not build a hook that waits for raw text on stdin. The old `sample-hooks` Perl/shell files demonstrate historical filter experiments and do not all match the current executable-hook API. Treat them as historical examples, not ready-to-install current hooks.

To transform text, implement FORMAT_FUNC in a sourced file instead.

## Sourced extension functions

`.veerc` is sourced in the running shell. `FORMAT_CUSTOM_DEFS` (default `./vee-custom.sh`) is sourced during ordinary action processing before formatter dispatch. A custom-function file is not loaded for the early listing path. Define functions in `.veerc` if they must affect initialization outside normal formatting.

| Extension variable | Called for | Contract |
|---|---|---|
| `FORMAT_FUNC` | Each enabled post presentation | Write HTML content to FINAL, or Gopher text to gFINAL; inspect `_OUTPUT_TYPE` |
| `OUTPUT_TOP`, `OUTPUT_BOT` | HTML presentation | Write opening/closing output to FINAL |
| `OUTPUT_TOP_GOPHER`, `OUTPUT_BOT_GOPHER` | Gopher presentation | Optional opening/closing functions; see formatter overwrite caveat below |
| `FORMAT_DISPATCHER` | Explicit `-f` selection | Takes the selected name; sets FORMAT_FUNC |
| `FORMAT_CUSTOM_DISPATCHER` | Unknown-to-built-ins format name | Same role for custom names |
| `CUSTOM_SETUP` | New-post setup | Initialize the chosen indexes; default is default_setup |
| `UPDATE_INDEX` | New-post final indexing | Receives HTML path, Gopher path, raw path, Gopher raw path, title |

Inactive-mode path arguments to UPDATE_INDEX may be empty; inspect GOPHERMODE. RAW and gRAW normally refer to the same stored source. FINAL/gFINAL refer to staging destinations during formatting and final paths afterwards. Do not construct final filenames by guessing timestamp/PID fields.

Most built-in Gopher formatters use `>` to replace gFINAL, so an OUTPUT_TOP_GOPHER preamble would be overwritten. A custom formatter must deliberately cooperate with any Gopher opening function; an OUTPUT_BOT_GOPHER trailer appended afterwards can be retained.

CUSTOM_SETUP/UPDATE_INDEX are new-post extension points, not universal callbacks for every management command. Built-in HTML title refreshing and Gopher regeneration are still used on maintenance paths. A custom index design needs its own tested maintenance/recovery strategy; merely changing UPDATE_INDEX is not a complete custom-index system.

Functions run with vee's `set -e` and disabled pathname expansion (`set -f`). Use POSIX shell, quote paths, avoid clobbering global state, and return nonzero on failure. They have more access than executable hooks and can change the publisher's behavior directly.
