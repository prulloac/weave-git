# Weave Git Source Provider

`weave-git` resolves local and remote git repositories into commit-pinned snapshots for Weave. It is
the first source-provider extension and speaks `weave.source/v1`.

```sh
git+https://host/team/repo.git
    -> resolve commit
    -> materialize a read-only worktree under WEAVE_CACHE_DIR
    -> hand the snapshot to Weave analyzers
```

## Status

This slice supports **local and remote repositories**. Remote fetch uses the operator's system
`git`, stores a bare mirror under `$WEAVE_CACHE_DIR/git`, and reuses cached commits when the remote
is unavailable in permissive mode. The provider emits generic synthetic documents, relations and
source metadata for new core versions while retaining legacy response fields for compatibility.

## Supported requests

```json
{
  "v": "weave.source/v1",
  "type": "source_request",
  "source_id": "src-8f3c2a1d4b5e6f7",
  "uri": "/home/user/src/weave",
  "ref": "HEAD",
  "cache_dir": "/home/user/.cache/weave",
  "options": {
    "provider_options": {"worktree": false, "depth": 1},
    "permissive": false
  }
}
```

The provider returns the stable worktree path, full commit, ref, repository name, README path, title
and description.

## Behavior

- `worktree: false` materializes a committed tree under
  `$WEAVE_CACHE_DIR/sources/<source_id>/worktree`.
- `worktree: true` returns the local checkout and records the current `HEAD` plus a dirty warning.
  Worktree mode is local-only.
- Remote URIs (`git+https`, `git+ssh`, SCP-like and `git+file`) are fetched into a bare mirror under
  `$WEAVE_CACHE_DIR/git/<host>/<owner>/<repo>.git`.
- `options.depth` passes a shallow-fetch hint to the mirror.
- `options.submodules` materializes committed submodule trees; `options.lfs` expands Git LFS objects
  through `git lfs pull`. Both default to off and use a temporary checkout under the cache.
- `options.history` returns recent commit metadata; `options.history_limit` defaults to 20 and is
  capped at 100. Host URLs are derived locally, without a hosting API.
- Provider options arrive in `options.provider_options` (`worktree`, `submodules`, `lfs`, `depth`,
  `history`, `history_limit`); legacy typed option fields remain accepted for compatibility.
  `--provider-option key=value` adds provider options from the CLI.
- The response includes generic `documents`, `relations` and `source_metadata`; legacy
  `repository`, `projects` and `commits` remain populated during the migration release.
- Snapshot worktrees contain no `.git` directory, including submodule metadata.
- Re-ingesting the same commit reuses the worktree.
- A ref or commit change replaces the worktree contents under the same path.
- If a remote is unreachable and the request is permissive, the cached commit for the same ref is
  reused with a warning; strict requests fail.
- Discovers `go.mod`, `package.json`, `Cargo.toml` and `pyproject.toml` projects, including nested
  monorepo roots, and returns their declared dependencies.
- `options.history` returns a bounded commit window for `Commit` graph nodes; `history_limit`
  defaults to 20 and is capped at 100.
- Remote repositories carry deterministic `host_kind`, `web_url` and `commit_url` metadata for
  GitHub, GitLab, Bitbucket and generic hosts, with no hosting API call.
- Missing READMEs produce a warning and an empty repository body.
- A root manifest description fills the repository description when the README has none.
- Unsafe symlinks are skipped with a warning.
- Snapshots enforce 4 MiB per file, 512 MiB per project and 10,000 files.
- Credentials are read from the operator's git configuration or SSH agent and never persisted.

## Snapshot diff

The provider advertises `diff` in its manifest capabilities and answers `source_diff_request`. A
request names two provider-resolved refs (`from`, `to`) and returns added, removed, modified and
renamed paths. `options.format` is `changes` by default; `patch` adds unified hunks for text files.
Binary changes report `binary: true` and carry no patch. Diff is read-only and deterministic, and it
never writes the repository or the bundle.

## Cache maintenance

```sh
weave-git gc --cache-dir "$WEAVE_CACHE_DIR" --json
weave-git gc --cache-dir "$WEAVE_CACHE_DIR" --keep src-8f3c2a1d4b5e6f7 --dry-run
```

`gc` removes stale `worktree.stage-*` and `worktree.old` trees, removes source caches without a valid
`state.json` or worktree, and runs `git gc --prune=now` on bare mirrors. Mirrors are never deleted.
When one or more `--keep` IDs are given, that set is authoritative: other source caches are removed.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/prulloac/weave-git/main/scripts/install.sh | sh
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/prulloac/weave-git/main/scripts/install.ps1 | iex
```

Installers default to a user-writable directory and never require administrator rights. A
bundle-local copy in `<bundle>/.weave/bin/` must be trusted first with
`weave extensions trust git <bundle>`.

## Develop

```sh
go build -o weave-git .
go test ./...
go vet ./...
./scripts/verify.sh
WEAVE_SOURCE=../weave ./scripts/integration.sh
```

Contract:
[`weave-git.md`](https://github.com/prulloac/weave-docs/blob/main/specs/weave-git.md).

## Issues

This repository does not accept issues. Report first-party defects in
[`prulloac/weave`](https://github.com/prulloac/weave/issues/new/choose).

## License

MIT.
