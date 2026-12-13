# Agents Guide

## Publishing

Do NOT run `npm publish` directly. Publishing is handled by GitHub CI via git tags.

To release a new version:

1. Bump the version in `package.json`
2. Commit and push to `main`
3. Run `make release` — this tags `v<VERSION>` and pushes the tag, which triggers `.github/workflows/release.yml`

The CI workflow runs `deps:prod` (swaps local file: deps for registry versions from `publish.deps.json`), builds, and publishes to npm + ClawHub.

If a release fails, use `make retry` to delete the tag and re-tag.

## Clean up what you create

- Keep track of what your task creates: worktrees and branches, build outputs and caches (`node_modules/`, build output), containers and their volumes, downloads, and scratch or evidence folders. Check free space with `df -h` before heavy builds and again when you finish.
- When the task's pull request merges or closes, or the task is dropped, remove all of it. First confirm nothing in it is uncommitted, unpushed or still running, and move anything worth keeping into the repo. Then say what you removed and how much space came back.
- Leave other sessions' and people's worktrees, caches and data alone unless the owner says otherwise. Trim shared caches (kache, the Docker build cache, package caches) only with their own commands, never by deleting their folders.
