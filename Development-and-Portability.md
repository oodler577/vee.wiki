# Development and portability

## Get the source

```sh
git clone git@github.com:oodler577/vee.git
cd vee
prove -lr t
```

The runtime is POSIX shell. Development tests use core Perl modules including Test::More, File::Temp, and TAP::Harness. No project-specific CPAN dependency is needed for the suite. Check the repository's AGENTS.md before making changes.

## Test commands

```sh
prove -lr t
prove -lv t/11-install.t
VEE_TEST_SHELL=/bin/dash prove -lr t
VEE_TEST_SHELL='/usr/bin/busybox sh' prove -lr t
prove -lr t xt
VEE_TEST_SEED=2007 prove -lr xt
```

Run from the repository root. Without VEE_TEST_SHELL the commands use their real shebangs. With it, wrappers force the selected interpreter for the publisher **and all companion commands**. VEE_TEST_SHELL is a test-harness setting, not a runtime vee configuration option.

Tests use disposable blogs, isolated HOME values, separate captured stdout/stderr, controlled editor/formatter/download fixtures, and timeouts. Installer download tests are mocked; running the suite does not publish a real blog or require a network service. Permission-denial assertions skip when the test process is root, and run as an ordinary user in relevant CI jobs.

The ordinary suite covers command options, input-byte preservation, HTML/Gopher output, metadata, ordering, config/paths/templates, editing, purge, failures, extension contracts, environment/permissions, publishing-helper arguments, and local/standalone installer behavior.

Extended tests add seeded input, larger rebuilds, concurrent writers, and interruption inside a hook. A failing seed is printed for reproduction. A finite passing suite supports tested behavior; it is not a proof that every Unix environment or failure sequence works.

## Portability CI

| Environment | Coverage |
|---|---|
| Ubuntu + dash | POSIX shell behavior with GNU tools |
| Ubuntu + bash | Another interpreter using the same toolchain |
| Ubuntu + BusyBox ash | Shell differences; tools remain the Ubuntu environment |
| Alpine | Actual BusyBox shell/userland, without groff/fmt; ordinary user tests |
| Native macOS | System shell and native utilities |
| FreeBSD VM | Actual FreeBSD shell/userland |
| Static job | ShellCheck warning-level checks and shell syntax checks, including installer |

Different shells on Linux are not a substitute for real BSD utilities. Actions are pinned to commit IDs. Portability and stress workflows use read-only tokens; the final release-publishing job alone requests contents write permission to attach assets and publish. The normal workflow runs on pushes and pull requests; its dash job also runs extended regressions. A separate manual/weekly workflow runs several seeds. Scheduled workflows become active according to GitHub's default-branch workflow behavior.

CI checks the environments available for that run. The matrix is not a claim of historical Bourne-shell compatibility or support for every server's gophermap dialect. Consult [current runs](https://github.com/oodler577/vee/actions), not a permanently hard-coded green badge assertion.

## Code checks and formatting

```sh
shellcheck -S warning install.sh bin/vee bin/vee-* bin/veecat bin/veels bin/veefind custom-formatters/*.sh
perltidy -l 500 t/*.t t/lib/*.pm xt/*.t sample-hooks/*.pl
```

The perltidy command writes formatted output according to perltidy's normal options; add your preferred in-place/backup options when intentionally updating files. The project preference is a 500-column maximum. Avoid formatting shell code with perltidy.

Add a regression case for each corrected defect. Preserve stored raw data, extension interfaces, existing filenames, and source attribution. Keep optional rendering/upload programs optional; new test tooling must not silently become a publisher dependency.

## Publishing a release

The tag-triggered Release workflow reuses the full portability matrix. A successful final job creates a draft release, uploads `install.sh` and `uninstall.sh`, and publishes it as the latest release. The tag must be reachable from master, its version must match `vee -v`, and `docs/releases/TAG.md` must exist. A previously published release is not silently overwritten.

Before tagging, update the standalone installer's pinned runtime commit to the intended tested code, prepare version-specific notes and download links, and merge the intended source into master. GitHub supplies the full source ZIP/tar.gz automatically; the two scripts are explicit downloadable assets. The stable [v2.0 release](https://github.com/oodler577/vee/releases/tag/v2.0) is the first use of this workflow.

## Updating the wiki

This wiki has its own Git repository:

```sh
git clone git@github.com:oodler577/vee.wiki.git
cd vee.wiki
```

Pages are Markdown files; Home.md is the landing page, _Sidebar.md supplies navigation, and _Footer.md supplies shared context. Check local links and shell examples before committing. Publish documentation with the same SSH remote. Runtime source changes belong in the main repository, not the wiki.
