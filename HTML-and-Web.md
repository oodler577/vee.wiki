# HTML and web publishing

## Basic web configuration

In a dedicated publication directory, a useful `.veerc` is:

```sh
INDEX=index.html
FORMAT_FUNC=with_no_formatting
_CUSTOM_UMASK=0022
GOPHERMODE=0
```

Then:

```sh
vee -t 'A web entry' -m 'An ordinary text entry.'
printf 'Another body.\n' | vee -b -t 'From stdin'
```

Default mode is HTML. `.vee/` contains raw source files and generated `.html` files. The index points into that directory. Default generated post pages include links to the index, raw source, and blog root.

`INDEX` is a filename, while `FORMAT` is the HTML extension. The `-f` option chooses a **formatter**, not an extension or a publishing protocol. Keep the ordinary `.vee/` and root-level index layout when using default relative links. Arbitrary nested indexes or moving the post store outside the served tree require custom link/template logic.

## Text, HTML, and summaries

The default wrapper uses a `<pre>` block. `-f none` copies the complete raw post into that wrapper, including its metadata header. Other formatters also receive the complete raw post unless a custom formatter strips it.

Bodies are not HTML-escaped. This permits intentional inline HTML, but means `<`, `>`, and `&` in ordinary prose may need entities if you want their literal appearance. vee is not an HTML sanitizer. Titles are escaped for default HTML title/index generation. Configured template/header/footer content and summaries are author-controlled HTML.

```sh
vee -t 'A linked post' -m 'Visit <a href="https://example.org/">this page</a>.'
vee -t 'With an index summary' -s 'A brief description shown under the link.' -m 'Longer body.'
```

A summary is added to the HTML index, not the raw metadata or Gopher map. A basic index recovery cannot reconstruct it. Avoid multiline summaries and preserve the index's structural comment markers when manually editing it.

## Appearance and rebuilding

[Templates and formatting](Templates-and-Formatting) describes `vee-top.tpl`, `vee-bottom.tpl`, custom rendering functions, and wrapping. Changing a template does not change already generated posts until you rebuild:

```sh
vee -R
```

Rebuilding retains raw files, dates, and filenames. It refreshes titles in existing default HTML links. It is not a complete index reconstruction and does not add all missing links back. Use [vee-rebuild](Companion-Tools) when recovering an index.

## Preview locally

Open `index.html` in a browser, or use an existing static server. If Python 3 is available, this optional preview serves only on the local machine:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000/index.html`. Python is a preview convenience, not a vee requirement. Test an actual post link and its raw-source link as well as the index.

## Hosting requirements

Publish the index **and** its `.vee/` contents; uploading only `index.html` leaves broken links. Your host must serve `.vee/` or you must deliberately adapt the layout and links. Web servers and static-site build pipelines can have dot-directory exclusion rules. Confirm the deployed files rather than assuming a successful upload means the site is usable.

Keep `.veerc`, custom code, locks, and recovery files out of public deployment where practical. Raw posts are intentionally linked by default: do not put private notes or credentials in post bodies. The [upload helper](Publishing-and-Hosting) excludes configuration, locks, recovery directories, and Git metadata, but does not make arbitrary contents of the publication root private.

Next: [Publishing and hosting](Publishing-and-Hosting).
