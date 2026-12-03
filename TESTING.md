# Testing Guide

This document describes how to run and extend the `lnk` test suite.

## Quick Start

Run the full quality gate:

```bash
make check
```

This runs `fmt`, `vet`, `lint`, unit tests, and integration tests. CI (`.github/workflows/ci.yml`) runs the same checks, with unit tests under `-race`.

## Running Tests

| Command | What it runs |
| --- | --- |
| `make test` | Unit tests (`go test ./...`) |
| `make test-integration` | Integration tests (`go test -tags integration ./tests/integration/`) |
| `make test-v` | Unit tests with verbose output |
| `make test-cover` | Unit tests with coverage, plus an HTML report in `coverage.html` |

### Git config isolation

`make test`, `make test-integration`, and CI set `GIT_CONFIG_GLOBAL=/dev/null` and `GIT_CONFIG_SYSTEM=/dev/null`, so tests never see your own git identity or settings. `make test-v`, `make test-cover`, and plain `go test` do not. A test that only passes because your machine has a global `user.name` will fail in CI. Reproduce CI locally with:

```bash
GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_SYSTEM=/dev/null go test ./service/ -run TestName
```

## Test Layers

### Unit Tests

Unit tests live next to the code they exercise (for example `service/add_test.go`) and use the standard `testing` package. They need `git` on `PATH` but no network access.

- `internal/*` package tests are table-driven and run with `t.Parallel()`.
- `service` tests are black-box (`package service_test`) and do **not** run in parallel, because the helpers set `HOME` and other environment variables with `t.Setenv`.
- `cmd` tests cover output formatting. `cmd/export_test.go` exposes `PrintRestore` and `PrintDoctor` to them.

### Integration Tests

Integration tests live in `tests/integration/`. Every file must start with `//go:build integration`. They run full workflows through the `service` API: dotfile setup, update, remove and restore, scope migration, recovery, format upgrade, and multi-machine sync through a bare remote.

`hooks_test.go` is the exception: it builds the real `lnk` binary with `go build`, installs the `post-checkout` hook, and runs actual `git checkout` commands against it.

## Scope Test Matrix

`lnk` has common, host, and project scopes. When adding tests for a command that accepts `--host`, cover both common and host scope. For project commands, set up a git repository with an `origin` remote unless you are testing the no-origin fallback.

| Scenario | Host argument | Storage directory | Index file |
| --- | --- | --- | --- |
| Common scope (default) | `""` or `"common"` | `common.lnk/` (v2) or repo root (v1) | `.lnk.common` (v2) or `.lnk` (v1) |
| Host scope | `"work"`, `"laptop"`, etc. | `<host>.lnk/` | `.lnk.<host>` |
| Project scope | N/A (project root path) | `projects/<project-id>/` | N/A (`.lnkinclude` patterns) |

## Helpers

All shared helpers live in `internal/testhelpers`.

### Repo setup

- `TestHome(t)`: temp `$HOME` with an initialized v2 repo at `$HOME/.config/lnk`. It also sets `XDG_CACHE_HOME` inside the temp home and clears `LNK_REGISTRY` so the project registry stays sandboxed, and gives the repo a local git identity for fixture commits. Use this by default.
- `TestHomeV1(t)`: temp `$HOME` with a v1 repo (`.lnkrepo` contains `version=1`, common files at the repo root, index in `.lnk`), built directly on disk.
- `TestHomeV1Legacy(t)`: a v1 repo with no `.lnkrepo` marker, as created by old versions. The format is detected from the `.lnk` index.
- `NewTestRepo(t)`: an uninitialized `Service` on a temp dir; call `InitRepo(t, svc)` to initialize it. It does not set `HOME`.

### Git and remotes

- `InitGitRepo(t, dir)`: `git init -b main` with a local test identity. Use it for project repos.
- `NewBareRemote(t)`: a bare repo to act as a remote.
- `PushInitialCommit(t, remote)`: creates a source repo with a v2 marker, pushes it to `remote`, and returns its path so more commits can be added before cloning.
- `CommitFile`, `CommitDeletion`, `CommitEmptyScope`: commit fixture changes made outside the service. `doctor --fix` returns `ErrDirtyTree` on an uncommitted tree, so commit setup changes before calling it.
- `ConfigureGitIdentity(t, repoPath)`, `RunGit`, `GitLog`, `RunCmd`: lower-level utilities.

### Filesystem and assertions

- `MakeFile`, `MakeDir`, `FileExists`.
- `AssertSymlink(t, path, target)`: asserts `path` is a symlink resolving to `target`.
- `AssertTracked`, `AssertNotTracked`: check the common-scope index.
- `AssertTrackedInScope`, `AssertNotTrackedInScope`, `ReadTrackerForScope`: check a named scope's index.

### Package-local helpers

Some helpers live in individual test files rather than `testhelpers`:

- `setupTrackedFile(t, repoPath, home, scope, relativePath, content)` (`service/remove_test.go`): writes storage, symlink, and index entry for a scope, and commits them, without going through `Add`.
- `initProjectRepo(t, dir)` (`service/project_test.go`): `InitGitRepo` plus an `origin` remote and an initial commit.
- `buildLnkBinary(t)` (`tests/integration/hooks_test.go`): builds the `lnk` binary for hook tests.

For project tests, compute the expected storage directory with `resolver.ResolveProjectID(ctx, projectRoot)` (or `resolver.LocalProjectID(root)` for repos with no origin).

## Key Edge Cases

When adding coverage, consider these regression-sensitive scenarios:

- **Symlinks cannot be added**: `lnk add` rejects symlinks and other non-regular files with `fs.ErrUnsupportedType`.
- **Backup on restore**: `restore`, `update`, `doctor --fix`, and `project restore` rename a real file in the way to `<path>.lnk-backup`, and fail with `ErrBackupExists` if that backup already exists.
- **Hooks never back up**: the hook path (`RestoreHook`, `ProjectRestoreHook`, `RunHook`) reports collisions and leaves the real file untouched. Assert that no `.lnk-backup` exists.
- **Dry-run**: `restore --dry-run`, `project restore --dry-run`, and `project sync --dry-run` report what would happen without creating symlinks or backups, or moving or deleting files.
- **Dirty tree**: `doctor --fix` and `push` return `ErrDirtyTree` when the repo has uncommitted changes.
- **Uninitialized repo**: commands that need a repo return `ErrNotInitialized`.
- **Outside a git repo**: project commands return `ErrOutsideGitRepo` when the path is not inside a git working tree.
- **Inside the lnk repo**: project commands return `ErrIsLnkRepository` for the lnk repo and for any repo containing `.lnkrepo` (clones).
- **No origin**: project commands fall back to a path-derived `local/<dir>-<hash>` ID instead of failing.
- **No patterns**: `project push` returns `ErrNoPatterns` when neither the global nor the local `.lnkinclude` has patterns.
- **Walk exclusions**: project walks skip `.git`, nested git repos (submodules, worktrees), and symlinks, so files already linked into storage are not re-pushed. `.lnkinclude` and `*.lnk-backup` are never stored.
- **Upstream-tracked files**: files tracked by the project's own git are skipped unless `force` is set.
- **Scoped commits**: project commands commit only `projects/`. Leave an unrelated uncommitted change elsewhere in the repo and assert it stays uncommitted.
- **Commit identity**: automatic commits are authored as `Lnk User <lnk@localhost>` and must not write `user.name`/`user.email` to the repo's `.git/config`.

## Writing New Tests

- Prefer table-driven tests with named subtests.
- Use `errors.Is` to assert sentinel errors; never match on error strings.
- Use `t.TempDir()` and `testhelpers.TestHome(t)`; never touch the real `$HOME` or registry.
- Do not call `t.Parallel()` in tests that use `t.Setenv` (including any test that uses `TestHome`); Go panics if you do.
- Integration tests must start with `//go:build integration`.
