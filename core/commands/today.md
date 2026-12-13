---
name: today
description: Start or continue today's daily log in your vault
---

Read `~/.claude/ops.config.md` first (YAML front matter; see `docs/config.md` in the repo). Use its defaults for anything missing.

1. Compute today's date as YYYY-MM-DD. Don't assume it.
2. Check `<vault>/<daily_dir>/<YYYY-MM-DD>.md`:
   - If it exists, read it and summarize what's already logged.
   - If not, create it with the header `# Daily Log — <YYYY-MM-DD>` and confirm it's ready.
3. If `keep_personnel_out_of_logs` is true, remind me that personnel and performance notes stay out of the log. Decisions and recommendations are fine.
4. Wait for me to tell you what to add.

Do not append anything until I say what to record.
