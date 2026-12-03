<p align="center">
  <source media="(prefers-color-scheme: dark)" srcset="images/lnk-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/lnk-light.png">
  <img alt="Project Logo" src="images/lnk-dark.png" width="128">
</p>

# lnk

[![Go Version](https://img.shields.io/github/go-mod/go-version/fuzzyporpoise/lnk)](https://go.dev/) [![License](https://img.shields.io/github/license/fuzzyporpoise/lnk)](./LICENSE) [![Build Status](https://img.shields.io/github/actions/workflow/status/fuzzyporpoise/lnk/ci.yml?branch=main)](https://github.com/fuzzyporpoise/lnk/actions)

**Lightweight git-native dotfiles management.**

lnk moves your dotfiles into a Git repository, symlinks them back to where they came from, and stays out of your way. Files can be shared across every machine, kept to a single machine profile (work, personal, laptop), or scoped to an individual project checkout without ever touching that project's own git history.

- [Install](#install)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Usage](#usage)
- [Project scope](#project-scope)
- [Configuration](#configuration)
- [Command reference](#command-reference)
- [Repo format (v1 and v2)](#repo-format-v1-and-v2)
- [Contributing](#contributing)

## Install

Use the install script:

```bash
curl -sSL https://raw.githubusercontent.com/fuzzyporpoise/lnk/main/install.sh | bash
```

Or download a binary from [releases](https://github.com/fuzzyporpoise/lnk/releases), or install with Go:

```bash
go install go.fuzzyporpoise.dev/lnk/v2@latest
```

Homebrew is not supported yet.

## Quick start

### Start a new dotfiles repo

```bash
lnk init                                  # create ~/.config/lnk
lnk add ~/.vimrc ~/.bashrc ~/.gitconfig   # move files into the repo and symlink them back
lnk add --host work ~/.ssh/config         # keep a file in the "work" profile only
cd ~/.config/lnk && git remote add origin git@github.com:you/dotfiles.git
lnk push
```

### Set up another machine

```bash
lnk clone git@github.com:you/dotfiles.git --bootstrap   # clone and run bootstrap.sh
lnk restore --host work                                 # symlink common + work files
```

### Day to day

```bash
lnk add ~/.config/ghostty                 # track something new (committed automatically)
lnk commit -m "tweak vim config"          # commit edits made to tracked files
lnk push                                  # share it
lnk update --host work                    # on other machines: pull and restore symlinks
```

## How it works

```text
Before: ~/.vimrc                (regular file)
After:  ~/.vimrc -> ~/.config/lnk/common.lnk/.vimrc   (symlink into the git repo)
```

lnk organizes files into **scopes**:

| Scope | Stored under | Restored when |
| --- | --- | --- |
| Common | `common.lnk/` | Always |
| Host | `<host>.lnk/` | You pass `--host <host>` |
| Project | `projects/<project-id>/` | You run project commands, or `update`/`restore` inside a project (see [Project scope](#project-scope)) |

A host is just a named profile (`work`, `personal`, `laptop`); it does not have to match the machine's hostname. Each common and host scope has a plain text index file at the repo root (`.lnk.common`, `.lnk.<host>`) listing tracked paths, one per line.

```text
~/.config/lnk/
├── .lnkrepo               # repo format marker
├── .lnk.common            # index of common files
├── .lnk.work              # index of work-only files
├── .lnkinclude            # optional global project patterns
├── bootstrap.sh           # optional setup script
├── common.lnk/
│   ├── .vimrc
│   └── .gitconfig
├── work.lnk/
│   └── .ssh/config
└── projects/
    └── github.com/you/app/
        └── .vscode/settings.json
```

A few behaviors apply everywhere:

- **Automatic commits.** Commands that change the repo (`add`, `create`, `move`, `remove`, `forget`, `format`, `doctor --fix`, `init`, and the project commands) commit for you, authored as `Lnk User <lnk@localhost>` so machine-made changes are easy to spot. That identity is passed per commit and never written to git config, so `git commit` and `lnk commit` keep using your own identity. Nothing is pushed until you run `lnk push`.
- **Backups on restore.** If `restore`, `update`, `doctor --fix`, or a project restore needs to place a symlink where a real file already exists, the file is renamed to `<path>.lnk-backup` first. Check for these after restoring onto a machine that already had configs.
- **Directories are tracked as a unit.** `lnk add ~/.config/nvim` symlinks the whole directory.

## Usage

### Track files

```bash
lnk add ~/.vimrc ~/.bashrc                # track existing files or directories
lnk add --host work ~/.ssh/config         # track in a host scope

lnk create ~/.zshenv                      # create an empty file and track it
lnk create --dir ~/.config/awesome        # create an empty directory and track it
lnk create ~/.config/awesome/             # same as --dir (trailing slash)

lnk move ~/.ssh/config --to-common        # move a tracked path between scopes
lnk move ~/.vimrc --to-host work

lnk remove ~/.vimrc                       # stop managing; put the real file back
lnk forget ~/.bashrc                      # stop managing; keep the copy in the repo
```

`create` arguments must all be the same kind (all files or all directories), and it refuses paths that already exist, live inside another git repo, or sit inside an already-managed directory. Directories get a `.lnkkeep` placeholder so git keeps them.

`forget` removes the symlink and index entry but leaves the stored copy in the repo, which is useful for temporarily stopping management of a path.

### Inspect

```bash
lnk list                                  # common files
lnk list --host work                      # one host scope
lnk list --all                            # every scope
lnk status [--color]                      # git status of the repo ("Remote not set" if no remote)
lnk diff [--color]                        # uncommitted changes
lnk home                                  # print the resolved repo path
```

`lnk list --all` marks each host scope `[active]` if at least one of its symlinks exists on this machine, or `[not installed]` otherwise.

### Sync

```bash
lnk push                                  # push existing commits
lnk pull                                  # pull repo changes only
lnk restore [--host work] [--dry-run]     # recreate symlinks without pulling
lnk update [--host work]                  # pull, then restore
lnk commit [-m "message"]                 # commit edits to tracked files
```

Tracking commands commit on their own, but editing a tracked file (say, `~/.vimrc`) writes straight through the symlink into the repo and leaves it dirty. Run `lnk commit` before `lnk push`, which refuses to push uncommitted changes.

### Bootstrap

Put a `bootstrap.sh` at the repo root to install packages or do other one-time setup.

```bash
lnk clone <url> --bootstrap               # run bootstrap.sh right after cloning
lnk bootstrap                             # run it manually
```

### Health checks

```bash
lnk doctor                                # audit common scope (plus --host H)
lnk doctor --all                          # audit every scope
lnk doctor --fix                          # apply safe automatic fixes
lnk doctor --fix --prune-empty            # also delete empty host scopes and project storage
```

`doctor` reports broken symlinks, invalid index entries, paths claimed by more than one scope, tracked paths that ended up inside another git repo, a missing repo marker, empty scopes, and project scope problems (orphaned storage, broken project symlinks, missing checkouts). Project findings include a suggested fix rather than being repaired automatically.

It also detects a **legacy commit identity**: older lnk versions wrote `Lnk User <lnk@localhost>` into the repo's `.git/config`, which overrides your real git identity. `lnk doctor --fix` removes it. Only that exact name and email pair is touched.

### Git hooks

Opt-in hooks restore missing symlinks automatically after git operations.

```bash
lnk hooks install                         # post-merge hook in the lnk repo
lnk hooks install --project               # post-checkout hook in the current project repo
lnk hooks uninstall [--project]
```

The `post-merge` hook runs after a `git pull` in the lnk repo and recreates missing common-scope symlinks. The `post-checkout` hook runs after switching branches in a project repo and recreates missing project symlinks. Unlike `restore`, hooks never create `.lnk-backup` files: if a real file is in the way, the hook reports the collision and leaves the file alone.

Hook scripts call `lnk hooks run <hook-name>` using the lnk binary that was present at install time.

## Project scope

Project scope backs up project-local files you do not want committed upstream, such as `.vscode/settings.json`, `.crush/crush.json`, `AGENTS.md`, or a `.envrc`. The files live in your lnk repo and are symlinked into the project checkout.

### Patterns

Patterns live in a `.lnkinclude` file and use `.gitignore` syntax, except that a match means "include".

- **Local patterns** live in the project root and apply to that project.
- **Global patterns** live at the lnk repo root (`~/.config/lnk/.lnkinclude`) and apply to every project. Local patterns are evaluated after global ones, so a local `!pattern` can exclude a global match.

### Workflow

```bash
cd ~/code/app                             # any git repo
lnk project init                          # create an empty .lnkinclude
lnk project add .vscode/settings.json     # add a pattern
lnk project add '.crush/**'
lnk project push                          # move matching files into lnk and symlink them back
lnk push                                  # share them

# on another machine
cd ~/code/app
lnk project pull                          # pull the lnk repo and restore this project's files
```

Global patterns:

```bash
lnk project add --global AGENTS.md        # include AGENTS.md in every project
lnk project add '!AGENTS.md'              # but not in this one
lnk project untrack --global AGENTS.md    # drop the global pattern
```

Quote patterns that start with `!` or contain globs so your shell does not expand them.

### Maintenance

```bash
lnk project list                          # effective global + local patterns
lnk project list --all                    # stored projects and file counts
lnk project sync [--dry-run]              # reconcile patterns, live files, and storage
lnk project sync --all                    # reconcile every known project
lnk project sync --prune-deletions        # also drop storage for files deleted locally
lnk project restore [--dry-run]           # recreate symlinks from storage
lnk project untrack '.crush/**'           # remove a pattern and put its files back
lnk project untrack --keep '.crush/**'    # remove a pattern but leave files managed
lnk project remove                        # stop managing the project and restore all files
lnk project forget                        # stop managing the project, keep stored files
lnk project cache --scan ~/code           # find local checkouts for the project registry
```

All project commands act on the current directory's repo; pass `--dir <path>` to target another.

### Automatic detection

`lnk update` and `lnk restore` also restore project scope when run inside a git repo that has a `.lnkinclude`, printing `(project scope: <id>)` to stderr. Pass `--no-project` to skip this.

### Things to know

- **Identity comes from `origin`.** Storage lives at `projects/<normalized-origin>/` (for example `projects/github.com/you/app/`). Repos without an `origin` are identified by a hash of their local path. Changing the remote, renaming the repo, or moving an origin-less checkout orphans the old storage, so run `lnk project remove` (or `forget`) first and `lnk project push` afterwards. If the remote already changed, point `origin` back at the old URL, run `lnk project remove`, restore the new URL, and `lnk project push`.
- **Files are tracked individually.** A `.todo/` pattern symlinks each file beneath it, not the directory, so new files are picked up on the next `project push` or `project sync`.
- **Files committed in the project are left alone.** If a match is tracked by the project's own git, push and sync skip it with a warning; `--force` overrides.
- **Deletions are explicit.** `project sync` reports stored files whose live copies were deleted, and only removes them with `--prune-deletions`.
- **Commits stay in `projects/`.** Project commands stage and commit only the `projects/` tree, so unrelated edits elsewhere in the lnk repo are never swept in.
- **The lnk repo protects itself.** Project commands refuse to run inside the lnk repo or any clone of it.
- **The registry is machine-local.** lnk records where each project is checked out in `$XDG_CACHE_HOME/lnk/registry.json` (default `~/.cache/lnk/registry.json`). It is updated by `project push` and `project sync`, used by `project sync --all` and `doctor`, and never synced. On a new machine, or after moving checkouts, run `lnk project cache --scan <dir>` to rebuild it.

## Configuration

### Repo location

The repo path is resolved in this order:

1. `--repo <path>`
2. `LNK_REPO`
3. `LNK_HOME`
4. `$XDG_CONFIG_HOME/lnk`
5. `~/.config/lnk`

### Environment variables

| Variable | Purpose |
| --- | --- |
| `LNK_REPO`, `LNK_HOME` | Override the repo location |
| `LNK_REGISTRY` | Override the project registry file path |
| `XDG_CONFIG_HOME` | Base directory for the default repo location |
| `XDG_CACHE_HOME` | Base directory for the default project registry |

### Global flags

| Flag | Default | Purpose |
| --- | --- | --- |
| `--repo <path>` | `~/.config/lnk` | Path to the lnk repository |
| `--no-project` | `false` | Skip automatic project scope detection in `update` and `restore` |

## Command reference

Run `lnk <command> --help` for full details, or see the man pages shipped with each release (`make man` generates them locally into `man/`).

| Command | What it does |
| --- | --- |
| `init` | Create or adopt a local lnk repo |
| `clone <url> [--bootstrap]` | Clone a remote lnk repo |
| `home` | Print the resolved repo path |
| `add [--host H] <path...>` | Track files (move into repo and symlink back) |
| `create [--dir] [--host H] <path...>` | Create empty files or directories and track them |
| `move <path> (--to-common \| --to-host H)` | Move a tracked path between scopes |
| `remove [--host H] <path>` | Stop managing a path and restore it locally |
| `forget [--host H] <path>` | Stop managing a path but keep the stored copy |
| `list [--host H \| --all]` | List tracked paths by scope |
| `status [--color]` | Show git status of the repo |
| `diff [--color]` | Show uncommitted changes |
| `commit [-m message]` | Stage all changes and commit |
| `push` | Push existing commits |
| `pull` | Pull repo changes |
| `restore [--host H] [--dry-run]` | Recreate symlinks without pulling |
| `update [--host H]` | Pull and recreate symlinks |
| `doctor [--host H \| --all] [--fix] [--prune-empty]` | Audit and repair repo health |
| `format [--v1 \| --v2]` | Show or migrate the repo format |
| `bootstrap` | Run `bootstrap.sh` |
| `project init` | Create `.lnkinclude` in the current repo |
| `project add [--global] <pattern...>` | Add include patterns |
| `project list [--all]` | Show effective patterns, or all stored projects |
| `project untrack [--keep] [--global] <pattern>` | Remove a pattern and unmanage its files |
| `project push [--force]` | Move matching files into lnk storage |
| `project sync [--all] [--dry-run] [--prune-deletions] [--force]` | Reconcile patterns, live files, and storage |
| `project restore [--dry-run] [--force]` | Recreate project symlinks from storage |
| `project pull [--force]` | Pull the lnk repo and restore project symlinks |
| `project remove` | Stop managing the project, restore files, delete storage |
| `project forget` | Stop managing the project, keep stored files |
| `project cache --scan <dir>` | Discover local checkouts for the project registry |
| `hooks install [--project]` | Install lnk's git hooks |
| `hooks uninstall [--project]` | Remove lnk's git hooks |
| `hooks run <hook-name> [args...]` | Entry point used by installed hook scripts |

## Repo format (v1 and v2)

New repos use the v2 layout shown in [How it works](#how-it-works). Repos created by older versions (including [yarlson/lnk](https://github.com/yarlson/lnk)) may use v1, which stores common files directly in the repo root and indexes them in `.lnk`:

```text
~/.config/lnk/
├── .lnk                   # index of common files
├── .lnk.work              # index of work-only files
├── .vimrc                 # common files live in the repo root
├── .gitconfig
├── .config/
│   └── ghostty
└── work.lnk/
    └── .ssh/config
```

Host scopes are identical in both formats. To check or change the format:

```bash
lnk format                                # print the current format
lnk format --v2                           # migrate to v2
lnk format --v1                           # migrate back to v1
lnk doctor --fix                          # required afterwards to repoint common symlinks
```

## Contributing

```bash
git clone https://github.com/fuzzyporpoise/lnk.git
cd lnk
make check    # fmt, vet, lint, unit and integration tests
```

## Acknowledgements

lnk started as a fork of [yarlson/lnk](https://github.com/yarlson/lnk) to add features I wanted, and became a standalone project after the original announced a v2 rewrite in Rust. The legacy code has since been cleaned up, with some opinionated changes along the way. It should still work with repos created by yarlson's tool, but backwards and cross compatibility are not guaranteed going forward, so use both at your own risk.

Project scope was inspired by [claytercek/offstage](https://github.com/claytercek/offstage). It felt like a natural extension of lnk, streamlined to fit the goal here: a targeted working snapshot of each of my machine profiles.

## Contributors

<a href="https://github.com/fuzzyporpoise/lnk/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=fuzzyporpoise/lnk" />
</a>

## License

[MIT](LICENSE)
