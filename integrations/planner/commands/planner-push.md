---
name: planner-push
description: Push a % complete update for one Microsoft Planner task, update its anchored bullet, and (if enabled) add a dashboard history entry.
---

Read `~/.claude/ops.config.md` first. If `integrations.planner.enabled` is not true, say so and stop. Requires `az login`.

## Arguments

- **taskId** (required): ask, or propose the anchor of the bullet we just worked on.
- **newPercent** (required): 0–100. Propose one from the work done if not given.
- **statusNote** (optional): ≤200 characters. Default to a one-liner from the session.

## Step 1: Confirm

```text
About to update:
  Task: <title> (<taskId>)
  Plan: <plan name>
  %:    <old> → <new>
  Note: <statusNote>

Writes to:
  1. Planner
  2. Dashboard history   (only if integrations.dashboard.enabled)
  3. <ops_file> bullet

Proceed? [y/N]
```

Never write without a yes, even when all arguments were passed.

## Step 2: Fetch task and etag

```bash
az rest --method GET --url "https://graph.microsoft.com/v1.0/planner/tasks/<taskId>"
```

## Step 3: PATCH percentComplete

```bash
az rest --method PATCH \
  --url "https://graph.microsoft.com/v1.0/planner/tasks/<taskId>" \
  --headers "Content-Type=application/json" "If-Match=<etag>" \
  --body '{"percentComplete": <newPercent>}'
```

On 412, re-fetch the etag and retry once. Then stop and report.

## Step 4: Dashboard history (if enabled)

Append `{date, action: statusNote, by: author}` to the project's history using the `dashboard-update` skill's fetch-then-append rule. If it fails, report it and continue.

## Step 5: Update the bullet

Edit the line containing `<!-- planner:<taskId> -->` to the new %. At 100%, flip `- [ ]` to `- [x]` and append `— *completed YYYY-MM-DD*`. No anchor means skip this step and say so.

## Step 6: Report

```text
✅ Planner    204  percentComplete 10 → 15
⏭  Dashboard  disabled
✅ Ops file   line 87 updated
```

## Rules

- Only `percentComplete` changes in Planner.
- If a step fails, leave the others alone and show what was and wasn't written.
