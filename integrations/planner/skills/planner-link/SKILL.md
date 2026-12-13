---
name: planner-link
description: One-time bootstrap that matches Microsoft Planner tasks to bullets in your ops file and embeds stable <!-- planner:TASK_ID --> anchors. Use when the user says /planner-link, or adds new Planner tasks that need linking.
---

# Planner link

Run once, or when you add tasks. Afterwards `/planner-pull` and `/planner-push` find every bullet deterministically.

## Step 0: Load config

Read `~/.claude/ops.config.md`. If `integrations.planner.enabled` is not true or `plans` is empty, say so, point to `examples/ops.config.full.md`, and stop.

Requires the Azure CLI signed in (`az login`).

## Step 1: Get your user ID

```bash
az rest --method GET --url "https://graph.microsoft.com/v1.0/me?\$select=id,displayName"
```

## Step 2: Pull tasks from every configured plan

For each `plans[].id`:

```bash
az rest --method GET --url "https://graph.microsoft.com/v1.0/planner/plans/<planId>/tasks"
```

Keep tasks assigned to you, plus unassigned ones (flag those). Capture `id`, `title`, `percentComplete`, `planId`.

## Step 3: Read bullets from `ops_file`

Capture every line shaped like:

```text
- [ ] <text> `(<owner>)` `<pct>%`
- [x] <text> `(<owner>)` ...
```

Record line number, checkbox state, text, owner, pct, and whether it already has an anchor.

## Step 4: Match

For each bullet without an anchor, score every task by text similarity: lowercase, strip punctuation, drop stopwords, compute token overlap (Jaccard). Prefer tasks from the plan whose name best fits the bullet's section. Keep the top 3 candidates above 30%.

## Step 5: Show the proposed mapping

```text
(L45) Ship monitoring integration (you) 10%
   → 1. "Monitoring integration"   95%  [Operations]  <taskId>
   → 2. "SIEM implementation"      42%  [Operations]  <taskId>
```

Also list unmatched bullets and unmatched tasks.

## Step 6: Confirm each

Ask per bullet: accept / skip / manual taskId. Default to the top candidate. "Accept all" only if the user asks for it.

## Step 7: Write anchors

One edit per bullet, appending a space and `<!-- planner:<taskId> -->`. Text, owner and pct stay unchanged.

## Step 8: Report

Counts of anchors added, bullets skipped, tasks still unmatched, bullets still unmatched.

## Rules

- Never anchor a bullet without confirmation.
- Never change a bullet that already has an anchor.
- Never propose a match below 30%.
