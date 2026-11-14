# Templates and formatting

## Built-in formatters

| Selection | Implementation | Important behavior |
|---|---|---|
| `-f default` | groff if available; otherwise fmt; otherwise fold | Availability can change the default appearance between machines |
| `-f none` | Literal copy | Preserves source text in output; no HTML escaping of the body |
| `-f fmt` | `fmt -w MARGIN` | Reflows text; requires fmt |
| `-f fold` | `fold -s -w MARGIN` | Wraps lines at spaces where possible |
| `-f groff` | `groff -man -Tascii`, then blank-line processing | Expects troff/man conventions; requires groff |

All built-in formatters receive the complete raw post, including date, title, separator, and body. `MARGIN` defaults to 67. `-c 72` applies to fmt/fold, and 0 selects their literal-copy path. It does not configure the built-in groff invocation. For consistent output across hosts, select a formatter explicitly.

```sh
vee -f fold -c 72 -t 'Wrapped text' -m 'A paragraph to wrap.'
```

groff is not Markdown. Lines beginning with troff control characters and backslash escapes can affect its rendering. Choose none/fold for deliberately literal text, or a [custom formatter](Custom-Formatters) for another markup language. The optional UTF-8 groff example is also documented there.

## Literal HTML templates

When present, `vee-top.tpl` replaces the built-in post opening, and `vee-bottom.tpl` replaces the built-in post closing. They do not replace the HTML index. Alternative filenames can be supplied with `-T` and `-B`, or TOP_TPL/BOT_TPL in config.

Templates are copied with `cat`. They do not expand `$TITLE`, `$DATE`, or template placeholders. To demonstrate a complete matching pair:

```sh
cat > vee-top.tpl <<'EOF'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>My vee post</title></head>
<body>
<nav><a href="../index.html">All posts</a></nav>
<main><pre>
EOF
cat > vee-bottom.tpl <<'EOF'
</pre></main>
</body>
</html>
EOF
```

This example assumes a root `index.html` and the default post-store layout. Match it with `INDEX=index.html`. The default renderer still emits HEADERTXT before the top template, then the formatted raw content, then a separator and FOOTERTXT before the bottom template.

If only one template exists, the other half falls back to its default; that may produce mismatched markup. Supply a matching pair. Rebuild existing posts after changing them:

```sh
vee -R
```

Use `-g -R` if both presentations should be regenerated.

## Headers, footers, and the index

HEADERTXT and FOOTERTXT are text/HTML settings, not pathnames. For example:

```sh
HEADERTXT='<!-- My publication -->'
FOOTERTXT='Written with vee.'
```

These affect post rendering. They do not change the generated HTML index's title, fixed markers, or powered-by footer. The built-in index has high numeric ordering markers in comments for fixed header lines and low markers for footer lines. Preserve those markers when adapting it: new links are inserted and the entire index is sorted by its semicolon-delimited numeric field. Ordinary unmarked multiline HTML/CSS is not a free-form index template.

For a substantially different index, use the [custom setup/update extension points](Hooks-and-Extensions) and maintain its editing/rebuild behavior deliberately.

## Dynamic renderers

For dynamic post titles or body-only rendering, define shell functions in `.veerc` or `vee-custom.sh`, and assign OUTPUT_TOP/OUTPUT_BOT/FORMAT_FUNC. They run inside vee's process and can access its variables. They must quote paths, write to the staged FINAL/gFINAL provided by vee, and honor the active output type. The [custom formatter example](Custom-Formatters) shows how to remove the raw metadata header without changing stored posts.

No built-in stylesheet compilation, theme manager, Markdown engine, image uploader, feed generator, or template-language interpolation is provided. Plain files and the extension functions are the customization interface.
