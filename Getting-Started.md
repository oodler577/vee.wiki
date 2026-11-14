# Getting started

## Make a publication directory

Install [all six commands](Installation) and choose a directory you own:

```sh
mkdir -p "$HOME/sites/my-vee"
cd "$HOME/sites/my-vee"
vee -v
```

A publication directory is the blog root. `.vee/` inside it stores posts; these are different directories. `vee -d DIRECTORY` selects the blog root, not the post store. The directory supplied with `-d` must already exist.

## Publish without opening an editor

```sh
vee -U -f none -I -t 'Hello, world' -m 'My first vee post.'
```

This creates `index.html` and one raw/HTML post pair in `.vee/`. `-U` requests publicly readable new files. `-f none` makes the first example independent of optional formatters. `-I` chooses `index.html` instead of the default `vee.html`.

Without persistent config, keep using `-I` for later commands involving that index. Otherwise a command using defaults can create or use `vee.html` instead.

## Make the choices persistent

Create `.veerc` in the blog root:

```sh
cat > .veerc <<'EOF'
INDEX=index.html
FORMAT_FUNC=with_no_formatting
_CUSTOM_UMASK=0022
EOF
```

Now the shorter commands use the same settings:

```sh
vee -t 'A second post' -m 'Another entry.'
vee -n
```

Configuration is optional and is sourced as shell code. Use config files you trust. [Configuration](Configuration) describes precedence and the full variable reference.

## Write in your editor

```sh
EDITOR=vi vee -t 'Written in my editor'
```

The editor opens a draft containing the body, rather than asking you to construct a raw metadata header. Save and exit successfully to publish. EDITOR defaults to `vi`; commands with ordinary whitespace-separated arguments are supported, such as `EDITOR='nano -w'` if nano is installed. Complex quoted editor command lines and executable paths containing spaces are not a robust interface; use a small executable wrapper in that case.

Supply `-t` when the title matters. Current 2.0 code uses a generated title when it is omitted; despite older help text, it does not prompt for a title. Titles cannot contain tabs or newlines.

## Pipe in text

```sh
printf 'A post from a pipeline.\n' | vee -b -t 'Piped text'
```

`-b` disables the editor and reads stdin until EOF. Backslashes, blank lines, and a missing final newline are preserved in the stored body. See [Batch and automation](Batch-and-Automation).

## Edit and rebuild

```sh
vee -n
vee -l
vee -r 1
vee -R
```

`-l` edits the latest raw post and regenerates its output. `-r 1` regenerates without editing. `-R` regenerates all raw posts using current formatting/templates. [Managing posts](Managing-Posts) explains numbering and deletion.

## Publish through another protocol

For Gopher only:

```sh
vee -G -f none -t 'My first phlog entry' -m 'Hello, Gopherspace.'
```

For both protocols:

```sh
vee -g -f none -t 'Available both ways' -m 'One source, two outputs.'
```

Read [HTML and web](HTML-and-Web) or [Gopher](Gopher) for hosting, URLs, and map details. vee generates files; it does not start a server or automatically upload them.
