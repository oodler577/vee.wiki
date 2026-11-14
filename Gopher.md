# Gopher phlogs

## Choose Gopher-only or combined publishing

| Mode | Option | Config |
|---|---|---|
| Gopher only | `-G` | `GOPHERMODE=2` |
| HTML and Gopher | `-g` | `GOPHERMODE=1` |
| HTML only | Default | `GOPHERMODE=0` |

For a Gopher-only blog, use this `.veerc`:

```sh
GOPHERMODE=2
FORMAT_FUNC=with_no_formatting
_CUSTOM_UMASK=0022
GOPHERMAP_HEADER='My phlog'
GOPHERMAP_FOOTER='Thanks for visiting.'
```

Publish:

```sh
vee -t 'First phlog entry' -m 'Hello, Gopherspace.'
printf 'Another day, another entry.\n' | vee -b -t 'From a pipe'
vee -n
```

Without that config, include `-G -U -f none` in the publishing command. `-f none` preserves deliberate text layout. For wrapping, try `-f fold -c 67`, or `-f fmt -c 67` if fmt is installed.

## Files and map records

| Path | Role |
|---|---|
| `.vee/*.raw` | Raw metadata and body |
| `.vee/*.txt` | Generated Gopher text |
| `gophermap` | Generated menu |
| `phlogsrc` | Symlink to the post store |

The generated map has a configured header, newest-first post records, a configured footer, and a generated-with-vee credit. Each record uses type `0` (text), a displayed date/title, a literal tab, and a selector beginning `phlogsrc/`:

```text
0[14 Nov 2026] First phlog entry<TAB>phlogsrc/POST-BASENAME.txt
```

`<TAB>` above explains the delimiter; the real file contains a tab. vee writes a server-side map, not a full Gopher network response. It does not put host/port fields into each generated record. Your server must understand that local map convention and resolve the selectors appropriately.

Plain-text output includes the raw metadata header unless your formatter changes that. By default the extension is `txt`; `GOPHER_FORMAT` changes the extension, not the formatter.

## Server integration

Use a Gopher server or existing hosting account that supports `gophermap`, the generated local-selector convention, and access through the `phlogsrc` symlink. Confirm its document root, symlink policy, public directory permissions, selector rules, and text encoding. vee does not configure a server or know your public hostname, port, or account selector.

Examples for a menu under a hypothetical account are `gopher://gopher.example.org/1/~user/phlog/` and a text selector beginning `/~user/phlog/phlogsrc/`. These are illustrative: use the actual selectors from your host. Check both the menu and a text item with a Gopher client. Consult [your server's documentation](https://github.com/gophernicus/gophernicus) for server-specific behavior; do not assume all servers interpret map files identically.

If `phlogsrc` already exists, vee does not replace it. Verify that it points to the intended post store, especially after changing DIR. Avoid using a shared manual menu as vee's generated map: dedicate a subdirectory or choose a separate map integration strategy.

## Map regeneration and manual entries

The map is regenerated from raw posts that have corresponding generated Gopher files. A text file with no matching raw metadata is not automatically a post. A raw post with no generated text is omitted until formatted.

Manual map edits are overwritten on the next new post, Gopher rebuild, or Gopher purge. Put persistent introductory/closing text in `GOPHERMAP_HEADER` and `GOPHERMAP_FOOTER`, or integrate a separate generated map into a manual parent menu using your server's conventions. Older help suggesting append-only behavior is obsolete.

## Editing, rebuilding, and moving from HTML

```sh
vee -l
vee -r 3
vee -R
```

Those use the Gopher-only config above. With no config, include `-G`. For a combined blog, use `-g` or `GOPHERMODE=1` consistently. To generate Gopher copies of existing HTML posts:

```sh
vee -R -g -U -f none
```

This adds Gopher output and rebuilds its map. Rebuilding does not create missing HTML index entries; a Gopher-first site may need HTML index recovery when first adding web output. See [Managing posts](Managing-Posts).

## Deleting a Gopher post

In Gopher-only mode, remove its record from the map, run `vee -G -p` to inspect candidates, then `vee -G -P` if the preview is correct. Do not publish or rebuild between removing the map record and purging: regeneration would put the entry back.

In combined mode, purge decisions use the HTML index. Remove the HTML link, inspect with `-g -p`, then purge with `-g -P`; the map is refreshed afterwards. Read [the deletion procedure](Managing-Posts) before doing this on a real blog.
