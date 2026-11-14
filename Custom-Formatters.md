# Custom formatters

## Choose the right interface

Use a sourced shell function when changing the post text presented to readers. Executable hooks are for checks/side effects and are not filters. A formatter does not need Perl; optional third-party tools are your choice and are not runtime dependencies for ordinary vee use.

The built-in dispatcher accepts `default`, `none`, `fmt`, `fold`, and `groff`. For another name, vee calls FORMAT_CUSTOM_DISPATCHER after sourcing FORMAT_CUSTOM_DEFS, default `./vee-custom.sh`. Define `custom_set_format_func NAME` there and assign FORMAT_FUNC.

## Complete example: show the body without its raw header

Create `vee-custom.sh` in the blog root:

```sh
format_body_only()
{
  case $_OUTPUT_TYPE in
    html) tail -n +7 "$RAW" >> "$FINAL";;
    gopher) tail -n +7 "$gRAW" > "$gFINAL";;
    *) die_error 'unsupported output type';;
  esac
}

custom_set_format_func()
{
  case $1 in
    body) FORMAT_FUNC=format_body_only;;
    *) die_error "bad format type: $1";;
  esac
}
```

Then publish or rebuild with the custom nickname:

```sh
vee -g -U -f body -t 'Body only' -m 'The metadata stays in the raw file.'
vee -g -U -f body -R
```

No chmod is required for a sourced function file. This changes presentation only; it does not delete raw metadata. The HTML body is still not escaped. For a persistent selection, set `FORMAT_FUNC=format_body_only` in `.veerc`; the function becomes available when `vee-custom.sh` is sourced. The `-f body` nickname is not automatically remembered between invocations.

## State available to a formatter

| Variable | Meaning while formatting |
|---|---|
| `_OUTPUT_TYPE` | `html` or `gopher` |
| `RAW` / `gRAW` | Full raw source for that mode |
| `FINAL` / `gFINAL` | Staged output destination |
| `TITLE`, `DATE` | Selected post metadata |
| `MARGIN` | Configured wrapping width |
| `WORK` | Private-to-the-operation working directory path |

For HTML, append the content to FINAL because the top renderer has already written the wrapper. For Gopher, choose replacement or append semantics consistently with any optional opening function. Do not change DIR, WORK, or metadata globals unnecessarily. Use unique variable names if local temporary state is needed; shell functions share the process's variables.

Do not assume variables for the inactive output mode are initialized. Avoid enabling global `set -u` in a sourced extension: that also changes vee itself. Return failure when your renderer fails so the publisher can report the problem.

## Bundled optional examples

Copy one of the repository's `custom-formatters/*.sh` files into the blog as `vee-custom.sh`, or set FORMAT_CUSTOM_DEFS to the desired file path.

| Example | Format nicknames | Extra program |
|---|---|---|
| `vee-custom-3rd-party.sh` | `par72`, `pandoc`, `markdown` | Matching par, pandoc, or markdown executable |
| `vee-custom-utf8.sh` | `null`, `groff-utf8` | None for null; groff-utf8 or groff for UTF-8 mode |

The third-party example converts HTML output with the selected program and leaves Gopher literal. It passes the complete raw source, including headers, to that program. It does not automatically implement body-only Markdown. If that matters, adapt it to strip the first six lines as above, then render the body into a temporary file before appending output. The surrounding HTML wrapper may also need matching templates, particularly if the converter emits block-level HTML.

The UTF-8 example prefers `groff-utf8`; otherwise it invokes `groff -man -Tutf8`. It supports both modes and uses vee's working directory rather than a shared fixed temporary filename. The `null` nickname is a literal-copy alias. Legacy function names in these examples are retained for compatibility.

Sourcing two example files in sequence does not combine their dispatchers: a later function definition replaces an earlier one. To support multiple sets of nicknames, write one dispatcher containing all the desired cases.

## Test changes

Use a disposable blog, publish in both modes, inspect raw and generated files, rebuild twice, and force your external program to fail. Confirm that old published output is not replaced with an empty successful-looking page. [Development and portability](Development-and-Portability) explains the existing automated extension tests.
