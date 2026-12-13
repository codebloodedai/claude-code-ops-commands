---
name: checkpoint
description: Save the session everywhere in one pass — daily log, vault project notes, and (if enabled) task tracker % and dashboard briefs. Use when the user says /checkpoint, "save everything", "wrap up the session" or "log what we did".
---

# Checkpoint

One-shot session save with a single confirmation. Targets:

1. Daily log, `<vault>/<daily_dir>/YYYY-MM-DD.md` (always)
2. Vault project notes, `<vault>/<projects_dir>/<slug>.md` (one per project touched)
3. Task tracker % (only if `integrations.planner.enabled`), using the `/planner-push` flow
4. Dashboard brief (only if `integrations.dashboard.enabled`), using the `dashboard-update` skill

## Step 0: Load config

Read `~/.claude/ops.config.md` (YAML front matter). Use defaults for missing keys (see `docs/config.md`). Disabled integrations are not mentioned again except in the final report.

## Step 1: Detect projects touched

Use the conversation, recent file edits and git state. Signals:

- Files edited inside a repo (under `repos_root` or listed in the `repos_section` of `ops_file`)
- Commits created this session
- Project slash commands invoked
- Deploys or releases that ran
- Vault notes updated

Build `{ project_slug: summary_of_work }`. If boundaries are ambiguous, ask. Don't guess.

## Step 2: Show scope and ask once

```text
Checkpoint scope (auto-detected):

  Project Alpha:
    - Fixed API routing bug
    - Merged fix/routing → main
    Signals: 3 commits in ~/code/project-alpha

Targets:
  [✓] <vault>/daily/2026-04-09.md        (append session summary)
  [✓] <vault>/projects/project-alpha.md  (status, changelog, next steps)
  [✓] Planner: "Project Alpha" 75 → 85   (only if enabled)
  [✓] Dashboard brief: Project Alpha     (only if enabled)

Proceed? [y / edit scope / abort]
```

## Step 3: Daily log

Append to today's log (compute the date). Header: `## <Project Name> — <one-line outcome>`, then 3–6 bullets with commit links and follow-ups.

- If today's log already has that project header, add `### <HH:MM> additional work` under it instead of duplicating.
- If `keep_personnel_out_of_logs` is true, never write personnel, HR or performance notes.
- If nothing material happened, still append a short "no material work" entry. The log is the audit trail.

## Step 4: Vault project notes

For each project, edit only the sections that changed: status line, a dated `## Session YYYY-MM-DD` changelog entry, next-steps checklist, known issues. Use surgical edits, never a full rewrite. If the note doesn't exist, ask before creating a stub.

## Step 5: Task tracker (if enabled)

For each project whose bullet in `ops_file` has a `<!-- planner:TASK_ID -->` anchor, follow `/planner-push`: propose the new %, confirm old → new, PATCH, update the bullet. Projects without an anchor are reported as skipped.

## Step 6: Dashboard (if enabled)

For each project with a dashboard entry, follow the `dashboard-update` skill in batch mode: one confirmation per project, history appended, never overwritten. If the dashboard is unreachable or auth fails, skip it and keep going.

## Step 7: After-checkpoint hook

If `after_checkpoint` is set, show the command and run it. Report its exit status.

## Step 8: Report

```text
Checkpoint complete (3 of 4 targets written)

  Daily log  │ ✅ appended 1 section
  Vault      │ ✅ project-alpha.md updated
  Planner    │ ⏭  disabled
  Dashboard  │ ⚠  auth failed — run /dashboard-update project-alpha to retry
```

## Rules

- Nothing is written before the Step 2 confirmation. After that, only ask about real ambiguities.
- Each target is independent. One failure never aborts the others.
- Never touch tracker-managed fields (title, due date, assignees). Only `percentComplete`.
- Report honestly. Never claim a write that didn't land.
