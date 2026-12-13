# Configuration

Every command and skill starts by reading `~/.claude/ops.config.md` (YAML front matter). If the file or a key is missing, the default below is used. Integrations are off unless enabled.

| Key | Default | Used by |
| --- | --- | --- |
| `vault` | `~/vault` | all |
| `daily_dir` | `daily` | today, checkpoint, vault |
| `projects_dir` | `projects` | status, vault, checkpoint |
| `index_note` | none | vault |
| `stale_days` | `14` | status, vault |
| `ops_file` | `~/CLAUDE.md` | status, checkpoint, planner |
| `priorities_section` | `Priorities` | status |
| `repos_section` | `Repos` | status, checkpoint |
| `repos_root` | `~/code` | status, checkpoint |
| `after_checkpoint` | none | checkpoint |
| `keep_personnel_out_of_logs` | `true` | today, checkpoint |
| `integrations.planner.enabled` | `false` | checkpoint, planner-* |
| `integrations.planner.plans` | none | planner-* |
| `integrations.dashboard.enabled` | `false` | checkpoint, dashboard-update |
| `integrations.dashboard.api_base` | none | dashboard-update |
| `integrations.dashboard.auth` | `none` | dashboard-update |
| `integrations.dashboard.token_env` | none | dashboard-update |
| `integrations.dashboard.author` | git `user.email` | dashboard-update, planner-push |

Paths may use `~`. On Windows, `~` means your user profile folder.

## Secrets

The config never holds secrets. For a dashboard that needs a token, set `auth: bearer-env` and `token_env` to the *name* of an environment variable. The skill reads the variable at run time and never prints it.

See [`examples/ops.config.minimal.md`](../examples/ops.config.minimal.md) and [`examples/ops.config.full.md`](../examples/ops.config.full.md).
