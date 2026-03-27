# Gitlet Wiki

> This is the source for the gitlet GitHub Wiki. Each top-level section corresponds to a wiki page.

---

## Table of Contents

- [Home](#home)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Command Reference](#command-reference)
- [Working With Multiple Gitlets](#working-with-multiple-gitlets)
- [How It Works](#how-it-works)
- [Edge Cases and Gotchas](#edge-cases-and-gotchas)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

---

## Home

`gitlet` gives you lightweight, local-only version control contexts inside any existing git repo. Files tracked by a gitlet have their own independent commit history, are automatically excluded from the outer repo via `.git/info/exclude`, and are never pushed to your team's remote.

### Why gitlet?

When you work inside a project repo, you often have files you want to version locally but should never be committed to the shared history:

- `.env.local` or credential files that contain machine-specific secrets
- Personal scratch notes or a `TODO.md` that lives alongside the code
- Local config overrides that differ from the team defaults

Your options without gitlet are all awkward: add to `.gitignore` (excluded but unversioned), commit to the repo (now everyone sees it), or maintain a separate repo elsewhere (context-switching just to track files that live *here*).

gitlet is the fourth option: version those files right where they live, privately, without touching the outer repo or `.gitignore`.

---

## Installation

### From crates.io

```sh
cargo install gitlet
```

### From source

```sh
git clone https://github.com/your-username/gitlet
cd gitlet
cargo build --release
```

The compiled binary is at `target/release/gitlet`. Add it to your `PATH`.

### Requirements

- Rust 1.82 or later
- libgit2 (bundled via the `git2` crate — no separate install needed)

---

## Getting Started

All gitlet commands must be run from inside an existing git repository.

### 1. Initialise a gitlet

```sh
cd my-project          # must be inside a git repo
gitlet init            # creates a gitlet named "default"
gitlet init secrets    # or give it a descriptive name
```

On first init, gitlet:
- Creates `.gitlet/<name>/` as a bare git repository
- Creates `.gitlet/config.toml` recording the new gitlet and setting it as active
- Adds `.gitlet/` to `.git/info/exclude` so the outer git never sees any of this

### 2. Track a file

```sh
gitlet add .env.local
```

This does two things atomically:
1. Stages `.env.local` in the active gitlet's index
2. Appends `.env.local` to `.git/info/exclude`

From this point on, `git status` and `git add .` in the outer repo will never touch `.env.local`.

To target a specific gitlet instead of the active one:

```sh
gitlet add .env.local --to secrets
```

### 3. Commit a snapshot

```sh
gitlet commit -m "initial tracked state"
```

gitlet reads your `user.name` and `user.email` from the outer repo's git config and uses them as the commit author. If those are not set, it falls back to `"gitlet user" <gitlet@local>`.

### 4. Check status

```sh
gitlet status          # all gitlets
gitlet status secrets  # one gitlet
```

Example output:

```
[secrets]   modified: .env.local
[notes]     clean
[scratch]   1 new file: todo.md
```

Status categories:
- **new file** — staged in the index but not yet committed
- **modified** — committed previously, but the on-disk content has changed since
- **clean** — no differences between the index and the working tree

### 5. View history

```sh
gitlet log             # active gitlet
gitlet log secrets     # named gitlet
```

Example output:

```
commit a1b2c3d
Author: Rahul <rahul@example.com>
Date:   Thu Mar 20 14:22:00 2025

    add local db credentials
```

---

## Command Reference

### `gitlet init [name]`

Creates a new gitlet. Defaults to `"default"` if no name is given. The first gitlet created in a repo automatically becomes the active gitlet.

```sh
gitlet init
gitlet init secrets
gitlet init personal-notes
```

**Errors:**
- `gitlet '<name>' already exists` — run `gitlet list` to see all gitlets

---

### `gitlet add <files>... [--to <name>]`

Stages one or more files in the target gitlet and excludes them from the outer git. If `--to` is omitted, files go to the active gitlet.

```sh
gitlet add .env.local
gitlet add notes.md todo.md
gitlet add config/local.yml --to scratch
```

**Warnings and errors:**
- If a file is already tracked by the outer git, gitlet prints a warning and tells you to run `git rm --cached <file>` to fully remove it from outer git's history.
- If a file is already tracked by a *different* gitlet, the command errors. A file can only belong to one gitlet.
- Re-adding a file to the *same* gitlet re-stages its current content (useful to stage modifications before a commit).

---

### `gitlet remove <file> [--to <name>]`

Removes a file from a gitlet's index and deletes its entry from `.git/info/exclude`. The file becomes visible to the outer git again as an untracked file.

```sh
gitlet remove .env.local
gitlet remove notes.md --to personal
```

**Notes:**
- The file is not deleted from disk.
- The commit history in the gitlet is not affected — past commits that included the file remain intact.

---

### `gitlet commit -m <message> [--to <name>]`

Creates a commit in the target gitlet from its current index.

```sh
gitlet commit -m "update token"
gitlet commit -m "checkpoint before refactor" --to scratch
```

Output: `[<name>] <short-sha> <message>`

---

### `gitlet status [name]`

Shows working-directory status for all gitlets (no argument) or a single named gitlet.

```sh
gitlet status
gitlet status secrets
```

---

### `gitlet log [name]`

Shows commit history for the active gitlet or a named one, in reverse chronological order.

```sh
gitlet log
gitlet log personal
```

If the gitlet has no commits yet: `No commits yet in gitlet '<name>'`

---

### `gitlet list`

Lists all gitlets in the current repo, with file counts and an active marker.

```sh
gitlet list
```

Example output:

```
* secrets    (active)   3 files tracked
  personal              1 file tracked
  scratch               2 files tracked
```

---

### `gitlet switch <name>`

Changes the active gitlet. The active gitlet is the default target for `add`, `commit`, `status`, and `log` when `--to` is not specified.

```sh
gitlet switch personal
```

The change is persisted to `.gitlet/config.toml`.

---

## Working With Multiple Gitlets

A repo can contain any number of named gitlets. Each has its own independent index, commit history, and tracked file list.

### Example: secrets + scratch

```sh
# Set up two gitlets
gitlet init secrets
gitlet init scratch

# Add files to each
gitlet add .env.local   --to secrets
gitlet add .env.test    --to secrets
gitlet add scratch.md   --to scratch

# Commit independently
gitlet commit -m "local credentials" --to secrets
gitlet commit -m "initial scratch"   --to scratch

# Check the full picture
gitlet list
# * secrets   (active)   2 files tracked
#   scratch              1 file tracked

gitlet status
# [scratch]   clean
# [secrets]   clean
```

### Switching the active gitlet

```sh
gitlet switch scratch
gitlet add new-idea.md             # goes to scratch, no --to needed
gitlet commit -m "new idea"
```

### The `--to` flag

`--to` overrides the active gitlet for a single command without permanently switching. Useful when you want to stay active on one gitlet but occasionally commit to another.

```sh
gitlet add token.txt --to secrets   # does not change the active gitlet
```

---

## How It Works

### Storage layout

```
my-project/
├── .git/
│   └── info/
│       └── exclude          ← gitlet-managed exclusions
├── .gitlet/
│   ├── config.toml          ← global config: active gitlet + registry
│   ├── secrets/             ← bare git repo
│   │   ├── HEAD
│   │   ├── config
│   │   ├── objects/
│   │   └── refs/
│   └── scratch/             ← another bare git repo
│       └── ...
└── src/
```

### Bare repos via libgit2

Each gitlet directory is a valid bare git repository created with `git2::Repository::init_bare()`. gitlet never shells out to `git` — all operations (staging, committing, log walking) go through the [libgit2](https://libgit2.org) C library via the `git2` Rust crate.

### Exclusion via `.git/info/exclude`

`.git/info/exclude` is git's local-only ignore file — it is never committed and never pushed. gitlet uses it exclusively (never `.gitignore`) so that exclusions are completely invisible to the team. The file is created if it does not exist. All entries written by gitlet are plain file paths, one per line.

### config.toml

`.gitlet/config.toml` is a TOML file that records which gitlets exist and which one is active:

```toml
active = "secrets"

[gitlets.secrets]
created = "2025-01-15T10:00:00Z"

[gitlets.scratch]
created = "2025-01-16T08:30:00Z"
```

This file is excluded from the outer git (via `.gitlet/` in exclude) and lives entirely on your machine.

---

## Edge Cases and Gotchas

### File already tracked by outer git

If you run `gitlet add` on a file that is already in the outer git's index (i.e., already committed to the team repo), gitlet will print a warning:

```
Warning: .env.local is currently tracked by git. Run: git rm --cached .env.local
```

gitlet still adds the file to the gitlet index and exclude file, but the outer git will continue to track the old committed version until you run `git rm --cached`. After that, the file disappears from the outer git history going forward (existing commits are unaffected).

### Re-staging a modified file

`gitlet add` on a file that is already in the same gitlet re-stages the current on-disk content. This is intentional — it is how you stage modifications before a commit.

```sh
echo "new secret" >> .env.local
gitlet add .env.local            # re-stage the modification
gitlet commit -m "rotate token"
```

### File outside the git repo

gitlet resolves all file paths relative to the git root. If you pass a path that is outside the root, the command errors: `'<path>' is outside the git repo`.

### Running outside a git repo

All gitlet commands require an outer git repo. Running gitlet outside one gives:

```
Error: Not inside a git repository
```

### Running before `gitlet init`

If you run any command (other than `init`) without having initialised at least one gitlet:

```
Error: No gitlets found. Run 'gitlet init' first.
```

---

## Limitations

| Limitation | Detail |
|---|---|
| Local only | Gitlets are never pushed. No remote, clone, or fetch support in v1. |
| No branching | Each gitlet has a single linear history on `main`. |
| No diff | There is no `gitlet diff` command. Use `gitlet log` to inspect history. |
| No destroy | Removing a gitlet must be done manually (see below). |
| One file per gitlet | A file can only be tracked by one gitlet at a time. |

### Manually removing a gitlet

Until `gitlet destroy` is implemented:

1. Delete `.gitlet/<name>/`
2. Remove the `[gitlets.<name>]` section from `.gitlet/config.toml`
3. If it was the active gitlet, update the `active` field in `config.toml`
4. Remove the file paths it managed from `.git/info/exclude`

---

## Roadmap

| Feature | Description |
|---|---|
| `gitlet push` | Push a gitlet as a git bundle or to a bare remote for backup or selective sharing |
| `gitlet branch` / `gitlet checkout` | Create and switch branches within a gitlet |
| `gitlet diff` | Show working-tree diff against the last gitlet commit |
| `gitlet destroy <name>` | Safely remove a gitlet and clean up all its exclusions in one command |
| Shell completions | Tab completion for commands and gitlet names (bash, zsh, fish) |
| `gitlet stash` | Stash uncommitted index state within a gitlet |

---

## Contributing

Contributions are welcome. The project is structured as a standard Rust binary crate:

```
src/
├── main.rs       ← CLI entry point and command dispatch
├── cli.rs        ← clap Cli struct and Commands enum
├── repo.rs       ← outer git root detection
├── config.rs     ← .gitlet/config.toml read/write
├── exclude.rs    ← .git/info/exclude read/write
├── gitlet.rs     ← core operations
└── error.rs      ← thiserror error types
tests/
└── integration.rs  ← end-to-end integration tests
```

### Running tests

```sh
cargo test                         # all tests
cargo test --test integration      # integration tests only
cargo test --lib                   # unit tests only
```

### Key invariants to preserve

- Never write to `.gitignore` — all exclusions go to `.git/info/exclude`
- `.gitlet/` must always be in `.git/info/exclude` after `init`
- Never shell out to `git` — use the `git2` crate for all git operations
- A file can only belong to one gitlet at a time
- All errors go to stderr; all normal output goes to stdout
