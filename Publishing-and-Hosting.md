# Publishing and hosting

vee generates static files. It does not run an HTTP/Gopher server, allocate a hostname, or choose where your files become public. Use a directory served by your host or generate locally and upload after publication succeeds.

## Web deployment

Deploy the root index and post directory together. Default post pages link to their raw sources. A server that blocks `.vee/` breaks both post and raw links; account for dot-directory rules in the server or static-site pipeline. A successful transfer is not proof that requests work: inspect the remote index, one HTML post, and one raw link.

With default relative links, use a root-level index and `.vee/` directly under the publication root. Custom nested layouts need custom templates/link generation.

## Gopher deployment

The host must support the generated map convention and the `phlogsrc` symlink (or your equivalent deliberate integration). Preserve the `.txt` outputs as well as the raw metadata used for future map rebuilds. Verify the menu and a text selector from a real client.

Changing the public hostname/port is normally server-side because generated records use local selectors. Moving the map into another menu directory can change how relative selectors resolve. Test after relocating it rather than guessing.

## vee-publish configuration and current limitation

Keep the helper's config separate from the blog-local `.veerc` to avoid the two meanings of DIR:

```sh
mkdir -p "$HOME/.config/vee"
cat > "$HOME/.config/vee/publish.veerc" <<'EOF'
DIR="$HOME/sites/my-vee"
EOF
```

The quoted heredoc deliberately preserves `$HOME` for expansion when the helper sources this file. The helper invocation is:

```sh
VEE_PUBLISH_CONFIG="$HOME/.config/vee/publish.veerc" vee-publish -v -s user@example.org:/srv/www/my-vee
```

Replace the destination with your own account/path. The helper requires local rsync and SSH and working remote access. It uploads the contents of DIR, not a wrapper directory. The config is trusted shell code. VEE_PUBLISH_CONFIG selects a file path, not a blog path.

## What the helper copies and excludes

The selected rsync flags are `-ptuvPzh --stats -e ssh`, with a source trailing slash and explicit excludes for `.vee.lock/`, `.vee-recovery/`, `.veerc`, and `.git/`.

- Hidden `.vee/` is included; the raw source is intentionally part of vee's publication layout.
- Other files in the publication root, including logs, hooks, backups, or unrelated hidden files, may also be uploaded. Keep unrelated private files elsewhere or use a deliberately tailored upload command.
- `-u` skips remote files newer than their local equivalents; unexpected remote edits can therefore affect updates.
- There is no `--delete`, so remote files can remain after local purge.
- There is no symlink-preservation flag `-l`. The helper may skip the Gopher `phlogsrc` link rather than deploy it. Verify or create it on the host, or use a transfer command explicitly preserving links.

**In the current 2.0 code, the helper also omits `-r`, so it does not recursively copy the directory source. Use the direct command below for actual full-blog deployment.** The helper interface is documented for completeness; it is not an atomic deployment system or a full mirror manager.

## Direct rsync with symlink preservation

For a host where preserving the Gopher link is appropriate, this is an alternative to the helper:

```sh
rsync -av --exclude='.veerc' --exclude='.git/' --exclude='.vee.lock/' --exclude='.vee-recovery/' "$HOME/sites/my-vee/" user@example.org:/srv/www/my-vee/
```

Review the path and excludes for your layout. `-a` preserves symlinks and other attributes, unlike the helper's current flag set. The command still does not delete remote-only files. Do not casually add `--delete` to a shared destination; a mirror-deletion policy needs its own deliberate scope and review.

## When to upload

Run deployment **after** vee returns successfully. Executable post-format hooks run before final index updates and can run twice for a combined post. A wrapper like the one in [Batch and automation](Batch-and-Automation) avoids uploading a new post before its index link exists.

Stop concurrent local writers during backup or deployment when you need a consistent snapshot. vee's lock protects its own operations, not independent rsync commands or manual edits.

## Permissions and private data

`-U`/umask `0022` permits public readability of newly created files; parent directories still need appropriate traversal permissions. `-u 0077` is useful for private local generation, but those files may not be readable by a separate server account until you intentionally adjust deployment permissions. Never use chmod 777 as a general solution.

Recovery drafts are stored in a mode-0700 recovery directory with mode-0600 files and are excluded by the helper. Those permissions do not replace a server/deployment policy, particularly if the server runs under the same account. Store no secrets in content you intend to publish.
