---
name: status
description: Cross-project status check from your ops file, vault and git. Read-only.
---

Read `~/.claude/ops.config.md` first (YAML front matter; see `docs/config.md` in the repo). Use its defaults for anything missing.

Give me a fast cross-project status check:

1. Read the `priorities_section` of `ops_file`. List each priority with its owner and % complete if present.
2. For each priority I own, check whether its note in `<vault>/<projects_dir>/` was updated in the last `stale_days` days. Flag stale ones.
3. For each repo listed in the `repos_section` of `ops_file` (names resolve under `repos_root`), run `git status -s` and report uncommitted changes.
4. On the same repos, run `git log --oneline @{u}..HEAD 2>/dev/null | head -3` and report unpushed commits.
5. Output one table: Priority | Owner | % | Vault freshness | Git state.

If a section or folder doesn't exist, say so in one line and skip that column. Do not modify anything.
