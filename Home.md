# vee 2.0 user guide

vee is a small command-line weblog and Gopher phlog publisher. Write in an editor or pipe text into it; your posts remain ordinary files. There is no database, web application, or mandatory configuration. The publisher is shell code; Perl is used for development tests only.

This wiki documents the 2.0 implementation merged into [the source repository](https://github.com/oodler577/vee). It describes actual behavior, including limitations where older comments or help text are optimistic. The stable [v2.0 release](https://github.com/oodler577/vee/releases/tag/v2.0) includes downloadable install.sh and uninstall.sh assets.

## Start here

1. [Install vee](Installation) into your own account without root access.
2. [Publish your first post](Getting-Started).
3. Choose [HTML/web publishing](HTML-and-Web) or [Gopher publishing](Gopher), or generate both from the same source.
4. Learn to [edit, rebuild, and delete posts](Managing-Posts).

## Guides and reference

| Topic | Page |
|---|---|
| Piped input, message arguments, cron, and wrappers | [Batch and automation](Batch-and-Automation) |
| Local settings and all configuration variables | [Configuration](Configuration) |
| Every vee command-line option | [Command-line reference](Command-Line-Reference) |
| HTML templates, text wrapping, groff, and appearance | [Templates and formatting](Templates-and-Formatting) |
| Executable hooks, timing, and shell extension points | [Hooks and extensions](Hooks-and-Extensions) |
| Custom formatters and optional Markdown tools | [Custom formatters](Custom-Formatters) |
| veels, veefind, veecat, vee-rebuild, vee-publish | [Companion tools](Companion-Tools) |
| Serving files, remote upload, and permissions | [Publishing and hosting](Publishing-and-Hosting) |
| Raw metadata, filenames, and publication sequence | [File format and internals](File-Format-and-Internals) |
| Errors, failed drafts, locks, and upgrades | [Troubleshooting and recovery](Troubleshooting-and-Recovery) |
| prove, portability CI, and contribution checks | [Development and portability](Development-and-Portability) |

## Three publishing modes

| Invocation | Outputs updated |
|---|---|
| `vee` | HTML posts and HTML index |
| `vee -g` | HTML and Gopher posts and indexes |
| `vee -G` | Gopher posts and Gopher map |

Use consistent settings when editing and rebuilding. Adding `-G` to a command does not remove HTML files that already exist.

## Project links

- [Source, issues, and pull requests](https://github.com/oodler577/vee)
- [Portability CI](https://github.com/oodler577/vee/actions)
- [Change log](https://github.com/oodler577/vee/blob/master/CHANGELOG.md)
- [Historical SDF home](https://git.sdf.org/pifty/vee)

The existing LICENSE contains WTFPL version 2. Historical embedded permission notices and contributor credits are retained; this wiki does not change licensing.
