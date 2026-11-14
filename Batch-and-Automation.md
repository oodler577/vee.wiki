# Batch input and automation

## Input choices

| Command shape | Behavior |
|---|---|
| `vee -t TITLE` | Open the editor on a body draft |
| `vee -t TITLE -m TEXT` | Publish the message without an editor |
| `vee -b -t TITLE` | Read stdin to EOF, without an editor |
| `vee -b -t TITLE -m TEXT` | Write message plus newline, then append stdin |

```sh
cat notes.txt | vee -b -U -f none -t 'Notes'
vee -b -U -f none -t 'Notes' < notes.txt
printf 'The piped part.\n' | vee -b -U -f none -t 'Combined input' -m 'An opening line.'
```

The first two are equivalent. In the third, `-m` contributes its own trailing newline; stdin is appended byte-for-byte. Empty batch input is a valid empty body with raw metadata. Binary data is not a promised use case.

Batch mode waits for EOF. It does not implement the timeout mentioned in some historical text. Message-only batch jobs should redirect stdin explicitly:

```sh
vee -b -U -f none -t 'A scheduled note' -m 'Message only.' < /dev/null
```

Without `-b`, `-m` does not also consume piped stdin. Title omission uses a generated timestamp/PID title; it does not pause for a prompt. Use a single-line title with no tabs.

## Preserve text safely

Use `printf '%s\n' "$text"` when the text comes from a variable. Shell `echo` implementations differ in their handling of `-n` and backslashes. vee's batch reader preserves blank lines, backslashes, leading spaces, and a missing final newline in the stored body. A formatter may subsequently alter the generated presentation; the raw source remains the preservation target.

## Cron and noninteractive jobs

Provide a working directory, PATH, mode, and umask explicitly. For example, the following is a standalone shell script you could call from cron:

```sh
#!/bin/sh
set -eu
PATH="$HOME/.local/bin:/usr/bin:/bin"
export PATH
cd "$HOME/sites/my-vee"
printf 'Generated at %s\n' "$(date)" | vee -b -U -g -f none -t 'Daily update'
```

The blog must already exist. `-U` avoids an interactive umask question. `-b` avoids an editor. The script does not invent a public URL or upload files. Supply any formatter dependencies on PATH if choosing an optional formatter.

## Deploy only after vee completes

A post hook is called before the index update. For a complete-site upload, use a wrapper after a successful vee command:

```sh
#!/bin/sh
set -eu
cd "$HOME/sites/my-vee"
vee -b -U -g -f none -t 'Automated post' < "$HOME/notes/entry.txt"
rsync -av --exclude='.veerc' --exclude='.git/' --exclude='.vee.lock/' --exclude='.vee-recovery/' ./ user@example.org:/srv/www/my-vee/
```

This direct rsync example preserves directories and symlinks; it requires rsync and working SSH access. It performs an upload when run, so adapt the destination to your own host. See [Publishing and hosting](Publishing-and-Hosting), including the current convenience-helper limitation.

## Failures and overlap

Nonzero status means the operation failed or was refused. A competing writer fails with a lock message instead of waiting; retry after the active operation finishes. There is no automatic retry queue. Do not launch overlapping cron jobs and assume both posts were accepted.

A POSIX shell pipeline normally reports the status of its last command. A failed producer can therefore leave vee with partial input while vee itself succeeds. Where producer success matters, generate into a temporary file, verify that step, and only then invoke vee with redirected input.

See [Troubleshooting and recovery](Troubleshooting-and-Recovery) for failed drafts and partial publication.
