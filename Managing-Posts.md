# Managing posts

Use the same blog root, index, and output mode as when creating the posts. Persistent [configuration](Configuration) makes that easier.

## Listing and numbering

```sh
vee -n
vee -o
```

`-n` lists newest first. `-o` lists oldest first. Displayed numbers are positions in that particular listing, not permanent identifiers. Editing and single-post rebuilding always count from **newest first**, beginning at 1. Use `vee -n` to select a number, even if you also inspect an oldest-first listing. New posts can shift the numbers.

## Editing

```sh
vee -l
vee -L 3
```

`-l` edits the latest raw post; `-L 3` edits the third latest. They automatically regenerate the selected output modes. Do not pass an additional `-r` just to make an edit publish.

The editor receives a staged copy of the complete raw post. Preserve its six-line metadata header; the title is on line 3 and the body starts on line 7. If the editor exits successfully, that raw copy replaces the stored source and output is regenerated. A subsequent formatter failure can leave the edited source saved while old generated output remains: fix the formatter and rebuild. Do not assume an all-or-nothing edit across the site.

## Reformat without editing

```sh
vee -r 1
vee -R
vee -R -g
```

The first regenerates the latest post. The second regenerates all raw posts using current format/templates. The third includes Gopher output. Valid single-post numbers are positive integers; missing posts fail.

Original dates, filenames, and raw contents survive a normal rebuild. Edited titles refresh in existing default HTML links and generated Gopher maps. Existing HTML index summaries are not recreated or changed merely because the body changed.

## Rebuild versus recover the index

`vee -R` regenerates post files and refreshes existing HTML links. It does not reconstruct all missing HTML index entries, custom index markup, or summaries. To recover a basic HTML index from raw metadata:

```sh
vee-rebuild > recovered-index.html
```

Inspect that file first. It uses a simpler layout and full stored dates. It does not create missing HTML post files; generate those with `vee -R` as needed. Recovered indexes do not contain the default index's numeric ordering markers, so installing one is a recovery starting point, not an assurance that future sorted appends will preserve its layout. See [Companion tools](Companion-Tools).

## Deleting posts

Back up the blog first. vee has no delete-by-number command. Deletion is based on posts whose generated filenames are absent from the selected publication index.

1. Remove the intended link from the HTML index. In Gopher-only mode, remove the map record instead.
2. Preview the candidates using the matching mode/index settings.
3. Confirm the list contains only the intended posts.
4. Purge with the same settings.

For a default HTML blog:

```sh
vee -p
```

If the preview is correct, the destructive command is:

```sh
vee -P
```

For an `index.html` blog without matching config, use `-I -p` and then `-I -P`. For Gopher-only, use `-G -p` and then `-G -P`. For combined mode use `-g` and edit the HTML index, which determines orphan status in that mode.

Purge removes the known raw, HTML, and Gopher files for an orphan. Files with unrelated suffixes are retained. This is permanent deletion, not a trash folder. Backups are your undo mechanism. Removing a link alone hides it from that index but does not erase the publicly addressable files.

Do not rebuild or publish between removing a Gopher-only record and purging it: map regeneration will restore the record while the source exists. Generated Gopher maps are refreshed after Gopher-enabled purge.

## Move or back up a blog

Copy the complete publication root, including hidden files and symlinks. Preserve raw sources, config, templates, and any intentional custom code. Copying only `*` can omit `.vee/` and `.veerc`. Work from a quiescent blog; raw and generated files are not a database transaction. After a move, check PATH, permissions, symlink targets, and the actual deployed links.
