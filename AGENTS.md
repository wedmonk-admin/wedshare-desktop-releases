# Mandatory Git Sync Rules for Codex Agents

## Before Every Coding Task
1. Run `git status` and inspect the current branch and working-tree changes.
2. Fetch the latest remote updates (`git fetch`).
3. Sync the current branch with its remote tracking branch. If working on a feature branch, ensure it is based on the latest `main` when appropriate.
4. Preserve uncommitted changes. Do not stash, reset, clean, overwrite, or discard user work automatically.
5. If syncing causes conflicts or requires a destructive action, stop and explain before proceeding.
6. Start coding only after confirming the working copy is up to date or explaining why safe sync could not be completed.

## Protect the Repository
- Read this file and other applicable project instructions before editing.
- Inspect architecture and relevant code; follow existing conventions.
- Avoid unnecessary rewrites and feature removals.
- Never force-push.
- Do not commit directly to `main` unless explicitly instructed.
- Do not commit or push unless explicitly requested.

## After Changes
- Run relevant tests, linting, type checks, or build checks where available.
- Report files changed, implementation, checks actually run, and issues.
- Never claim a check passed unless it was run.

## Sync/Conflict Safety
If local and remote changes conflict or safe sync is unclear, stop and ask. Never blindly choose local or remote versions.
