# Configuration reference

## Location and precedence

vee reads `.veerc` from the publication root after processing `-d`. No configuration is required. Built-in defaults apply first, then `.veerc`; explicitly supplied public command-line settings are reapplied where supported, including index, mode, title, summary, templates, width, hook path, and umask. `-f` is dispatched after loading custom formatter definitions. Action flags such as batch/edit/list select the operation.

`.veerc` is sourced shell code, not INI, YAML, or a passive variable file. Quote strings normally; functions can be defined there. It can execute arbitrary shell commands, so do not source somebody else's config without reviewing it. Paths are generally relative to the publication root, not the checkout or the config file's original source directory.

```sh
INDEX=index.html
DIR=.vee
GOPHERMODE=1
FORMAT_FUNC=with_no_formatting
_CUSTOM_UMASK=0022
GOPHERMAP_HEADER='My combined blog and phlog'
GOPHERMAP_FOOTER='Thanks for reading.'
```

## Publishing and display settings

| Variable | Default | Meaning |
|---|---|---|
| `INDEX` | `vee.html` | Root-level HTML index path |
| `DIR` | `.vee` | Post store; not the blog-root selector |
| `FORMAT` | `html` | HTML output extension |
| `RAWEXT` | `raw` | Raw-source extension |
| `GOPHERMODE` | `0` | 0 HTML, 1 both, 2 Gopher |
| `GOPHER_FORMAT` | `txt` | Gopher output extension |
| `GOPHERMAP` | `gophermap` | Generated Gopher map path |
| `GOPHERMAP_HEADER` | Built-in welcome text | Map opening text |
| `GOPHERMAP_FOOTER` | Built-in quotation | Map closing text |
| `MARGIN` | `67` | Width used by fmt/fold; 0 selects literal output for those formatters |
| `HEADERTXT` | Empty | Text emitted before the HTML top template/wrapper |
| `FOOTERTXT` | Powered-by/copyright text | HTML footer text emitted before the bottom template/closing wrapper |
| `TOP_TPL` | `./vee-top.tpl` | Optional literal HTML top template |
| `BOT_TPL` | `./vee-bottom.tpl` | Optional literal HTML bottom template |
| `_CUSTOM_UMASK` | Empty | Apply an explicit umask during the operation |
| `DEFAULT_TITLE` | Timestamp/PID entry title | Used when no title is supplied |
| `EDITOR` | Environment value, otherwise `vi` | Editor command |

Keep active raw and generated extensions different. Combined mode also requires different HTML/Gopher extensions. vee rejects collisions that could overwrite source. Changing DIR or extensions does not move or convert existing posts; plan a manual migration and link repair.

## Formatting and extension settings

| Variable | Default | Purpose |
|---|---|---|
| `FORMAT_FUNC` | groff/fmt/fold selected by availability | Formatting function name |
| `FORMAT_DISPATCHER` | `default_set_format_func` | Maps `-f` names to formatting functions |
| `FORMAT_CUSTOM_DISPATCHER` | `custom_set_format_func` | Handles non-built-in `-f` names |
| `FORMAT_CUSTOM_DEFS` | `./vee-custom.sh` | Optional sourced function definitions |
| `PREFORMAT_HOOK` | `./vee-pre` | Executable pre-format hook |
| `POSTFORMAT_HOOK` | `./vee-post` | Executable post-format hook |
| `OUTPUT_TOP` | `output_top` | HTML opening renderer |
| `OUTPUT_BOT` | `output_bottom` | HTML closing renderer |
| `OUTPUT_TOP_GOPHER` | Empty | Optional Gopher opening renderer |
| `OUTPUT_BOT_GOPHER` | Empty | Optional Gopher closing renderer |
| `CUSTOM_SETUP` | `default_setup` | New-post index setup function |
| `UPDATE_INDEX` | `default_update_index` | New-post index update function |

Function-valued variables name functions defined in the same shell; they are not arbitrary quoted shell command lines. External executable hooks use a separate interface. See [Hooks](Hooks-and-Extensions) and [Custom formatters](Custom-Formatters).

## Generated metadata and internal state

`DATE`, `YEAR`, `TIME`, `SEC`, and `PUBLISHED` are generated from the clock. `PUBLISHED` is the HTML index date string; changing it does not rewrite stored raw dates. Rebuilds reload DATE and TITLE from the raw source. `TITLE` and `SUMMARY` are per-operation content settings. Avoid changing timestamp variables just to backdate display: filenames, ordering, and map dates have separate dependencies.

`RAW`, `gRAW`, `FINAL`, `gFINAL`, `RAWNAME`, `gRAWNAME`, `FINALNAME`, `gFINALNAME`, `DRAFT`, `WORK`, `ARCH`, and the sorting/action variables are runtime state or legacy extension variables. In particular, the publisher resets DRAFT to its locked working path; the commented DRAFT assignment in the historical sample is not a supported draft-location setting. Do not change internal variables casually.

## Permissions

`-U` means umask `0022`; `-u 0077` requests private new files. Batch mode otherwise respects the caller's umask. For non-batch publication, an unusual umask may trigger a question; an explicit appropriate setting avoids that. The configured mask is applied during action processing; the post-store directory is created earlier using the incoming mask. On a first run with a restrictive caller umask, even `-U` can therefore leave a non-traversable store for a separate server account. Inspect directory permissions deliberately. Umask also cannot repair access to existing parent directories. Public readability is not a substitute for protecting config and failed drafts.

## Companion-tool differences

`veels` reads local config, then parses its flags; its `-d` selects the post store. `veefind` and `vee-rebuild` use `-d` for the blog root. `veels`/`veefind` use `EXT`, default `raw`; changing RAWEXT alone does not automatically change their standalone default extension. Use `veels -e EXT` or an intentional tool-specific configuration.

`vee-publish` reads a separate user-level config, normally `~/.veerc`, or the path in `VEE_PUBLISH_CONFIG`. Its `DIR` means the complete publication root. Do not confuse that with the main publisher's DIR. See [Companion tools](Companion-Tools).
