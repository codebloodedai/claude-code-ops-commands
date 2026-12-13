# Claude Code Ops Commands

[![CI](https://github.com/codebloodedai/claude-code-ops-commands/actions/workflows/ci.yml/badge.svg)](https://github.com/codebloodedai/claude-code-ops-commands/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Commands and skills for Claude Code that keep your daily log, project notes and task list in sync from one terminal session. They're Markdown prompts, not scripts, so you can read and change all of them.

I built these for my own workflow and cleaned them up so they work with yours.

## What's here

```text
core/                       works with any folder of Markdown notes
  commands/status.md        /status      cross-project recon: priorities, stale notes, git state
  commands/today.md         /today       start or continue today's daily log
  commands/vault.md         /vault       load your notes index, flag stale notes
  skills/checkpoint/        /checkpoint  save the session everywhere, one confirmation

integrations/               optional, off until enabled in config
  planner/                  Microsoft Planner sync via the Azure CLI
    skills/planner-link/    /planner-link  one-time: link tasks to bullets with anchors
    commands/planner-pull.md /planner-pull read-only diff, Planner → ops file
    commands/planner-push.md /planner-push push one task's % back to Planner
  dashboard/                any project dashboard with a small REST API
    skills/dashboard-update/ /dashboard-update edit a project brief

examples/                   ops.config (minimal + full) and an example ops file
docs/config.md              every config key and its default
```

## Install

Core (macOS, Linux, Git Bash):

```bash
mkdir -p ~/.claude/commands ~/.claude/skills
cp core/commands/*.md ~/.claude/commands/
cp -r core/skills/* ~/.claude/skills/
cp examples/ops.config.minimal.md ~/.claude/ops.config.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\commands", "$HOME\.claude\skills" | Out-Null
Copy-Item core\commands\*.md "$HOME\.claude\commands\"
Copy-Item -Recurse core\skills\* "$HOME\.claude\skills\"
Copy-Item examples\ops.config.minimal.md "$HOME\.claude\ops.config.md"
```

Then edit `~/.claude/ops.config.md` to point at your notes folder and ops file.

Add an integration by copying its `commands/` and `skills/` the same way, then set `enabled: true` for it in your config (see `examples/ops.config.full.md`).

## How it fits together

- **Config, not hard-coded paths.** Everything reads `~/.claude/ops.config.md`. Missing keys fall back to defaults ([docs/config.md](docs/config.md)).
- **One confirmation.** Nothing writes until you say yes.
- **Anchors, not title matching.** Synced bullets carry `<!-- planner:TASK_ID -->`, which survives renames and rewording.
- **Each target fails alone.** If the dashboard is down, your notes still get written.
- **No secrets in config.** Tokens come from an environment variable you name.

Typical day: `/status` and `/today` at the start, `/checkpoint` at the end. Add `/planner-pull` and `/planner-push` if you track work in Planner.

## Upgrading from 0.1

- Files moved from `commands/` to `core/` and `integrations/`. Remove the old copies from `~/.claude/commands/` and reinstall.
- `checkpoint`, `planner-link` and `pulse-update` are skills now. You still run them as `/checkpoint` and `/planner-link`.
- `/pulse-update` is now `/dashboard-update`.
- Placeholders like `<YOUR_PLAN_ID_1>` are gone. Put plan IDs and the dashboard URL in `ops.config.md`.

## Status

🟢 Active. Issues and PRs welcome. See the [contribution guide](https://github.com/codebloodedai/.github/blob/main/CONTRIBUTING.md).

## License

MIT
