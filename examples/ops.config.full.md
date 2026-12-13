---
# Full ops config. Copy to ~/.claude/ops.config.md and edit.
# Every key is optional. Defaults are listed in docs/config.md.

# Markdown vault (any folder of notes)
vault: ~/vault
daily_dir: daily              # daily logs: <vault>/<daily_dir>/YYYY-MM-DD.md
projects_dir: projects        # one note per project: <vault>/<projects_dir>/<slug>.md
index_note: index.md          # optional master index, relative to vault
stale_days: 14                # project notes older than this are flagged

# Your ops file: priorities, tasks and the repo list
ops_file: ~/CLAUDE.md
priorities_section: Priorities
repos_section: Repos          # a table or list of repo paths in ops_file
repos_root: ~/code            # used when a repo is listed by name only

# Optional command to run after /checkpoint writes (backup, sync, git push)
after_checkpoint: ""          # e.g. "git -C ~/vault commit -am checkpoint && git -C ~/vault push"

# Personnel/HR notes never go in daily logs (on by default, recommended)
keep_personnel_out_of_logs: true

integrations:
  planner:
    enabled: true
    plans:
      - name: Operations
        id: <PLANNER_PLAN_ID>
      - name: Projects
        id: <PLANNER_PLAN_ID>
  dashboard:
    enabled: true
    name: Exec dashboard
    api_base: https://dashboard.example.com/api   # must expose GET/PATCH /projects/{id}
    auth: bearer-env              # none | bearer-env | browser
    token_env: DASHBOARD_TOKEN    # name of the env var holding the token, never the token itself
    author: you@example.com       # written as "by" on history entries
---

# Ops config

Read by the ops commands and skills. Only the front matter above matters; this text is for you.
Never put secrets in this file. Tokens come from environment variables named here.
