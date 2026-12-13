# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/). Versions: [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-13

### Changed

- Split into `core/` (generic: status, today, vault, checkpoint) and optional `integrations/` (Microsoft Planner, project dashboard).
- `checkpoint`, `planner-link` and `pulse-update` are now Claude Code skills. Simple commands stay commands.
- `/pulse-update` renamed to `/dashboard-update` and generalized to any dashboard exposing `GET`/`PATCH /projects/{id}`.
- All hard-coded paths, plan names and placeholders replaced by one config file, `~/.claude/ops.config.md`, with documented defaults.
- Planner and dashboard steps in `/checkpoint` only run when enabled in config.
- README shortened and rewritten. Added Windows install steps.

### Added

- `examples/ops.config.minimal.md` and `examples/ops.config.full.md`.
- `docs/config.md` listing every key and default.
- Dashboard auth modes: `none`, `bearer-env` (token read from a named env var), `browser`.
- `after_checkpoint` hook for backup or sync commands.
- CI: Markdown lint via the shared CodeBloodedAI workflow.

### Removed

- Hard-coded vault sync script call from `/checkpoint` (use `after_checkpoint`).

## [0.1.0] - 2026-04-09

- Initial release: eight slash commands for Planner, an exec dashboard, a Markdown vault and CLAUDE.md.
