<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img alt="notebook (nb)" src="assets/logo-light.png" width="560">
  </picture>
</p>

[![CI](https://github.com/midori-0/notebook/actions/workflows/ci.yml/badge.svg)](https://github.com/midori-0/notebook/actions/workflows/ci.yml)

`notebook` (`nb`) is a Rust CLI that stores numbered notes in a single plain-text `.nb` file with an identifier dictionary at the top. Each note carries a sequential number, a UTC timestamp, a title, and one or more identifiers, so callers can inspect the dictionary and headers before reading individual note bodies.

```text
$ nb ids backend.nb
auth: Login, sessions and tokens
perf: Performance measurements and hotspots

$ nb list backend.nb -i auth
4 2026-11-09T12:56:12Z [auth] Refresh tokens rotate on every use
9 2026-11-10T09:14:03Z [auth,perf] Login p99 is 800 ms, mostly bcrypt

$ nb show backend.nb -n 9
@@ 9 2026-11-10T09:14:03Z [auth,perf] Login p99 is 800 ms, mostly bcrypt
Measured with wrk against staging. bcrypt at cost 14 accounts for 610 ms.
```

No server or database is required; the only runtime dependency is `clap`.

## Install

```bash
cargo install --git https://github.com/midori-0/notebook
```

From a local checkout, run `cargo install --path .`. Both install identical `notebook` and `nb` binaries.

## Quick start

```bash
nb make backend.nb
nb add backend.nb -i 'auth:Login, sessions and tokens' -t "Refresh tokens rotate on every use" \
  --text "Reusing an old refresh token revokes the whole family."
nb add backend.nb -i auth -t "Session cookie settings" <<'EOF'
- HttpOnly, Secure, SameSite=Lax
- 14-day sliding expiry
EOF
nb list backend.nb -i auth
nb edit backend.nb 1 --text "Reusing an old refresh token revokes every token in its family."
```

`nb add` prints the assigned note number. When `--text` is omitted (or set to `-`), the body is read from stdin. New identifiers must include a definition on first use (`-i 'name:meaning'`); subsequent notes pass `-i name`.

## Commands

### Write

| Command | Behavior |
|---|---|
| `nb make <file.nb>` | Create an empty notebook |
| `nb add <file> [-i ID]... [-t TITLE] [--text BODY]` | Append a note and print its number |
| `nb edit <file> <n> [-t TITLE] [--text BODY] [-i ID]...` | Update fields of note `n` in place and update its timestamp. `-i` replaces the identifier list; `--text -` reads stdin |
| `nb rmid <file> <id>... [-n N]...` | Remove identifiers from the dictionary and all notes, or only from the `-n` notes. Alias: `nb untag` |
| `nb link <file.nb> <out.nt> [filters]` | Write a `.nt` link pointing to a filtered selection of notes |

### Read

| Command | Behavior |
|---|---|
| `nb ids <file>` | Print the identifier dictionary |
| `nb list <file> [filters]` | Print matching note headers |
| `nb show <file> [filters]` | Print matching full notes |

### Trash and recovery

| Command | Behavior |
|---|---|
| `nb rm <file> <n>...` | Move notes and any `.nt` links whose selection becomes empty to the trash |
| `nb trash <file>` | List trashed notes, deletion times, and associated links |
| `nb restore <file> <n>...` | Restore notes under their original numbers along with their links |
| `nb purge <file> <n>...` or `--all` | Permanently delete entries from a notebook's trash |
| `nb purge --orphans` | Remove trash directories whose notebooks no longer exist |

### Filters

`list`, `show`, and `link` accept:

- `-n <num>`: match any listed note number (repeatable).
- `-i <id>`: match notes carrying all listed identifiers (repeatable).
- `--since <prefix>` / `--until <prefix>`: inclusive UTC timestamp bounds; any prefix (e.g. `2026-11` or `2026-11-09`) works.

All commands accept a `.nt` link path anywhere a `.nb` file is expected: `nb show docs/api.nt` prints the link's selection, and `nb add docs/api.nt ...` writes to the target notebook.

## Links (`.nt`)

A `.nt` file stores a relative path to a `.nb` file and a filter selection, allowing relevant notes to be referenced next to source files without duplicating text:

```bash
nb link backend.nb services/auth/auth.nt -i auth
nb link backend.nb handoff.nt -n 30 -n 31
```

The notebook tracks registered `.nt` paths in its header. When `nb rm` deletes every note referenced by a link, the link is moved to the trash with those notes and restored by `nb restore`. Links that still match remaining notes are left untouched.

## Trash

Deleted notes and links are stored under `~/.cache/notebook/<uid>/` (`$XDG_CACHE_HOME/notebook/<uid>/` when set, or `%LOCALAPPDATA%\notebook\<uid>\` on Windows). Because each notebook carries a persistent `uid`, its trash remains associated across file moves and renames.

Trash entries expire after 30 days by default (override via `NB_TRASH_DAYS`). Note numbers are never reused, so restored notes retain their original numbers and link targets do not drift.

## Benchmarks

Run with [`bench/bench.py`](bench/bench.py) on an Apple M5 Max (macOS 26.6) against synthetic 40-topic notebooks. Wall times are medians of 30 runs (15 at 100,000 notes) and include process startup.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bench-lookup-dark.svg">
  <img alt="Tokens read per topic lookup comparing a markdown notes file against nb" src="assets/bench-lookup-light.svg" width="720">
</picture>

Topic lookup runs `nb ids`, `nb list -i <topic>`, and `nb show` for three matching notes, compared against reading a single `NOTES.md` with the same contents (tokens estimated as `bytes / 4`):

| Notes | Markdown file | `nb` | Ratio |
|---:|---:|---:|---:|
| 100 | 10.8K | 1.2K | 9x |
| 1,000 | 109K | 1.5K | 71x |
| 10,000 | 1.1M | 9.6K | 113x |
| 100,000 | 10.8M | 90.7K | 119x |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bench-latency-dark.svg">
  <img alt="Median wall-clock latency by notebook size" src="assets/bench-latency-light.svg" width="720">
</picture>

| Notes | File | `ids` | `list` | `list -i` | `show -n` | `add` | `edit` | `rm` |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 100 | 0.04 MB | 2.2 ms | 1.8 ms | 1.8 ms | 1.8 ms | 2.0 ms | 6.6 ms | 10.9 ms |
| 1,000 | 0.44 MB | 1.7 ms | 2.0 ms | 1.9 ms | 1.9 ms | 2.2 ms | 6.6 ms | 10.5 ms |
| 10,000 | 4.3 MB | 1.9 ms | 4.2 ms | 3.8 ms | 3.6 ms | 4.0 ms | 9.7 ms | 17.1 ms |
| 100,000 | 43.3 MB | 2.0 ms | 25.8 ms | 21.8 ms | 19.8 ms | 20.5 ms | 32.8 ms | 54.2 ms |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bench-memory-dark.svg">
  <img alt="Peak RSS memory by notebook size" src="assets/bench-memory-light.svg" width="720">
</picture>

To reproduce:

```bash
cargo build --release
python3 bench/bench.py    # writes bench/results.json
python3 bench/plot.py     # regenerates charts in assets/
```

## File format

```text
notebook v1
uid backend.nb-64c6f45652a04287
id auth: Login, sessions and tokens
last 9
link services/auth/auth.nt

@@ 4 2026-11-09T12:56:12Z [auth] Refresh tokens rotate on every use
Reusing an old refresh token revokes the whole family.

```

| Field | Description |
|---|---|
| `uid <id>` | Persistent notebook ID and trash directory name |
| `id <name>: <meaning>` | Identifier dictionary entry |
| `last <n>` | Highest note number allocated |
| `link <path>` | Registered `.nt` link path, relative to the notebook directory using `/` separators |
| `@@ <n> <timestamp> [<ids>] <title>` | Note header, followed by body lines and a blank line |

Body lines starting with `@@` or `\` are escaped with a leading `\`. Timestamps use UTC RFC 3339 so prefix filtering matches lexicographically.

## Implementation notes

- Streaming reads process 64 KB chunks with word-at-a-time newline scanning, keeping roughly one note in memory (~2.5 MB peak RSS up to 100,000 notes). `nb ids` stops after reading the header dictionary.
- Writers acquire a lock file in the cache directory rather than locking the `.nb` file directly, allowing concurrent reads on Windows where file locks are mandatory.
- Full-file rewrites (`edit`, `rm`, `restore`, `rmid`, `link`, and `add` with a new identifier) write to a temporary file, fsync, and atomically rename over the target. `rm` writes to the trash before replacing the notebook; a crash between the two leaves the note in both locations rather than dropping it.
- There is no built-in full-text body search; lookups filter by identifier, note number, and timestamp, and `.nb` files can be searched directly with `grep` or `rg`.

## Claude Code integration

### `/notebook` skill and hooks

[`skills/notebook/`](skills/notebook/SKILL.md) provides usage instructions and toggles notebook mode:

```text
/notebook on       require approval before creating new note .md files; inject nb rule on session start
/notebook off      use markdown normally; use nb only when requested
/notebook status   print current mode
```

The mode defaults to `on` and is stored in `~/.claude/notebook-mode` (override via `NB_MODE_FILE`). Two shell hooks (requiring `jq`, or Git Bash on Windows) enforce it:

- [`hooks/session-start.sh`](hooks/session-start.sh): injects [`skills/notebook/rule.txt`](skills/notebook/rule.txt) on session start, resume, clear, or compaction while mode is `on`.
- [`hooks/md-guard.sh`](hooks/md-guard.sh): prompts for confirmation before creating new `.md` files except standard repository files (`README.md`, `CHANGELOG.md`, `CLAUDE.md`, `AGENTS.md`), files under `.claude/`, or non-note files under an existing `docs/` directory (note-like filenames such as `PLAN.md`, `NOTES.md`, and `handoff.md` still prompt inside `docs/`).

Setup:

```bash
ln -s "$PWD/skills/notebook" ~/.claude/skills/notebook
```

Add both hooks to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "/path/to/notebook/hooks/session-start.sh" } ] }
    ],
    "PreToolUse": [
      {
        "matcher": "Write",
        "hooks": [ { "type": "command", "command": "/path/to/notebook/hooks/md-guard.sh" } ]
      }
    ]
  }
}
```

Do not put the notebook rule directly in `~/.claude/CLAUDE.md`, otherwise `/notebook off` cannot disable it.

### `nb-diff` plugin

[`plugins/nb-diff/`](plugins/nb-diff/) renders `nb` write commands (`make`, `add`, `edit`, `rmid`, `rm`, `restore`, `link`) as native Claude Code file-diff cards for the `.nb` file without changing command output or token usage:

```bash
claude plugin install nb-diff --marketplace midori-0/notebook
```

## Development

```bash
cargo test
cargo clippy --all-targets -- -D warnings
hooks/md-guard.test.sh
claude plugin test plugins/nb-diff
```
