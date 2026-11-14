# Installation

## Install directly from GitHub

Run these as your normal user:

```sh
curl -fsSL https://github.com/oodler577/vee/releases/download/v2.0/install.sh -o install.sh
sh install.sh
```

The default destination is `$HOME/.local/bin`. No sudo, Git, build step, or Perl is required. The standalone installer needs `curl` or `wget` to retrieve the six commands. To obtain the installer with wget instead:

```sh
wget -O install.sh https://github.com/oodler577/vee/releases/download/v2.0/install.sh
sh install.sh
```

If the destination is not on PATH, the installer prints an export command. For the default location:

```sh
export PATH="$HOME/.local/bin:$PATH"
vee -v
```

Add the export to the startup file used by your shell if you want it in future sessions. The installer does not modify startup files or blog configuration.

## Choose another prefix

`--prefix` means the directory **containing** `bin`, not the binary directory itself:

```sh
sh install.sh --prefix "$HOME"
```

That installs into `~/bin`. Another example:

```sh
sh install.sh --prefix "$HOME/apps/vee"
export PATH="$HOME/apps/vee/bin:$PATH"
```

Relative prefixes are resolved against the directory from which you run the installer. Spaces and apostrophes in prefixes are supported. `sh install.sh --help` prints usage. If HOME is unset, supply a prefix.

## Install from a checkout or archive

```sh
git clone git@github.com:oodler577/vee.git
cd vee
sh install.sh
```

The SSH clone requires GitHub SSH authentication. You can instead download and extract a repository archive, then run its installer. If the script finds an adjacent `bin/vee`, it copies the adjacent commands; it does not download them. Alternatively, put the checkout's `bin/` directory on PATH.

## What gets installed

| Command | Purpose |
|---|---|
| `vee` | Create and manage posts |
| `veels` | List post filenames |
| `veefind` | Find post files recursively |
| `veecat` | Extract raw metadata or body |
| `vee-rebuild` | Recover a basic HTML index |
| `vee-publish` | Optional rsync/SSH upload |

Install the complete set together. The main publisher invokes companion commands through PATH. Templates, examples, documentation, and config are not automatically copied into your blog.

## Requirements and source selection

The runtime targets POSIX `sh` and common Unix utilities, including `awk`, `sed`, `sort`, `fold`, `find`, `head`, `tail`, `cut`, and `date` supporting `+%s`. groff and fmt are optional; default formatting chooses groff, then fmt, then fold. Explicitly selecting an unavailable formatter fails. The upload helper additionally needs rsync and SSH.

A standalone installer defaults to the tested commit pinned inside the script, **not** whatever happens to be the current branch head. To choose a different source explicitly:

```sh
VEE_REF=master sh install.sh
```

VEE_REF can be a branch, tag that actually exists, or commit SHA. It applies to downloads, not adjacent-file installation. Choosing a moving branch opts into that branch's contents.

## Updating and removing

Re-run the installer to replace all six commands. It fetches/copies and syntax-checks everything before replacements begin. A download failure leaves the previous commands intact. A filesystem failure during final replacements may leave a partial update; correct the error and rerun. Existing destination directories and symlinks are refused rather than overwritten.

The complementary uninstaller is attached to the [v2.0 GitHub release](https://github.com/oodler577/vee/releases/tag/v2.0):

```sh
curl -fsSL https://github.com/oodler577/vee/releases/download/v2.0/uninstall.sh -o uninstall.sh
sh uninstall.sh --dry-run
sh uninstall.sh
```

`--dry-run` lists existing command paths without removing them. The default target is `~/.local/bin`, matching install.sh. Supply the **same prefix** used for installation; for example, remove a `~/bin` installation with:

```sh
sh uninstall.sh --prefix "$HOME"
```

A custom prefix can be combined with `--dry-run`. Relative prefixes resolve from your current working directory, just as they do during installation. `--help` prints usage. Missing commands are ignored and repeated uninstallation succeeds. The script can run from a checkout or as a standalone downloaded file and has no network, Git, or Perl dependency after downloading.

Only the six named commands are removed. Blog posts, `.veerc`, templates, hooks in your blogs, recovery files, unrelated executables, installation directories, and shell startup/PATH settings are retained. The script does not search PATH or remove installations under other prefixes. Review your selected prefix before running it.

Directories, symlinks (including dangling ones), or special files at command paths cause failure before any command is removed. A filesystem failure during deletion can still leave a partial uninstall; fix the error and rerun. There is no automatic backup of removed executable files; reinstall if you want the commands again.
