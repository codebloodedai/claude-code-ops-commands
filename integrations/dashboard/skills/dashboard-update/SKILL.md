---
name: dashboard-update
description: Update a project brief on a project dashboard (history, next actions, risks, current reality) from the work done this session. Use when the user says /dashboard-update or asks to update the dashboard or a project brief. Formerly /pulse-update.
---

# Dashboard update

Editorial update of a project brief. `/planner-push` handles % complete; this skill handles the narrative.

## Step 0: Load config

Read `~/.claude/ops.config.md`. If `integrations.dashboard.enabled` is not true or `api_base` is unset, say so and stop.

Auth, from `integrations.dashboard.auth`:

- `none` — plain requests
- `bearer-env` — send `Authorization: Bearer $<token_env>`. Read the variable at run time. Never print, log or echo the token.
- `browser` — the API needs a signed-in browser session. Reuse an open, signed-in browser tab if a browser tool is available. Otherwise ask the user to sign in, and stop.

## API contract

The dashboard must expose:

- `GET  <api_base>/projects` and `GET <api_base>/projects/{id}`
- `PATCH <api_base>/projects/{id}` taking any subset of the fields below

Projects are keyed by tracker task ID when the Planner integration is used, or by any stable ID otherwise.

| Field | Type | Rule |
| --- | --- | --- |
| `brief.objective` | string | Rarely changes |
| `brief.currentReality` | string | Reflects the latest material change |
| `brief.risks` | string[] | Add new, remove resolved |
| `nextActions` | `{ action, owner, dueDate }[]` | Replaced on write |
| `history` | `{ date, action, by }[]` | Append-only |
| `priority` | int | Don't touch unless asked |

Tracker-managed fields (`title`, `percentComplete`, `dueDate`, `assignees`) are off-limits here.

If your dashboard uses different field names, edit this table. The rest of the skill follows it.

## Step 1: Pick the project

Use the argument (name or ID) if given. Otherwise propose the project this session was clearly about, resolving its ID through a `<!-- planner:<id> -->` anchor in `ops_file` if present. If unclear, list projects from the API and ask.

## Step 2: Fetch and show the current brief

Objective, current reality, risks, next actions, last 5 history entries.

## Step 3: Propose updates from what actually happened

- **History:** always, one sentence, `YYYY-MM-DD: <action>`
- **Next actions:** usually. Drop completed, add new, keep the rest. Unknown owner or date stays `null`.
- **Risks:** sometimes. Short, starting with the problem.
- **Current reality:** only if it materially changed.
- **Objective:** almost never.

## Step 4: Confirm per field, then the batch

For each field show before/after: keep / edit / skip. Then show the full payload once and ask "Write to dashboard? [y/N]".

## Step 5: PATCH

Send only confirmed fields. For `history`, fetch the current array and append. Never overwrite it. `by` is `author` from config.

## Step 6: Report

One line per field: written, unchanged or failed. On partial failure, say exactly what landed.

## Rules

- Never write without the final yes.
- Never invent owners, dates or work that didn't happen this session.
- If the project has no anchor in `ops_file`, you can still update it. Suggest `/planner-link`.
