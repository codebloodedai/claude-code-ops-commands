---
name: planner-pull
description: Pull your Microsoft Planner tasks, diff them against your ops file, and optionally update the markdown. Read-only against Planner.
---

Read `~/.claude/ops.config.md` first. If `integrations.planner.enabled` is not true or `plans` is empty, say so and stop. Requires `az login`.

## Step 1: Get your user ID

```bash
az rest --method GET --url "https://graph.microsoft.com/v1.0/me?\$select=id,displayName,mail"
```

## Step 2: Pull tasks from every configured plan, in parallel

```bash
az rest --method GET --url "https://graph.microsoft.com/v1.0/planner/plans/<planId>/tasks"
```

## Step 3: Keep tasks assigned to you

Capture `id`, `title`, `percentComplete`, `dueDateTime`, `bucketId`, `@odata.etag`.

## Step 4: Read anchors from `ops_file`

Map each `<!-- planner:<taskId> -->` to its line number, % and text.

## Step 5: Delta report, one section per plan

- ✅ synced — anchored and % matches
- 🟡 drift — anchored, % differs (Planner wins)
- 🔴 unlinked — no anchor yet
- ⚫ orphan — anchor points at a task that no longer exists

Columns: Status | Title | Planner % | Ops file % | Due | Bucket

## Step 6: Propose changes

- Drift: before/after of the bullet line
- Unlinked: suggest which section it fits (don't insert)
- Orphan: suggest replacing the anchor with `<!-- planner:closed -->`

Ask: "Apply these N changes to `<ops_file>`? [y/N]"

## Step 7: Apply if confirmed

One surgical edit per drifted bullet. Never rewrite the file.

## Rules

- No writes to Planner.
- Never edit a bullet without an anchor.
- On 401/403, tell the user to run `az login` and stop.
- If there are no anchors yet, say "run /planner-link to bootstrap" and print the task list.
