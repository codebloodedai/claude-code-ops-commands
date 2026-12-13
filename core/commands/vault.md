---
name: vault
description: Load your vault context and flag stale or recently updated notes. Read-only.
---

Read `~/.claude/ops.config.md` first (YAML front matter; see `docs/config.md` in the repo). Use its defaults for anything missing.

1. If `index_note` is set, read `<vault>/<index_note>`.
2. List `<vault>/<daily_dir>/` and show the last 3 daily log filenames.
3. List `<vault>/<projects_dir>/` with modification dates.
4. Flag any project note not updated in `stale_days` or more days.
5. Make no edits. This is a context load only.

Then wait for my next instruction.
