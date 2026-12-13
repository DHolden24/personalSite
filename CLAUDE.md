# CLAUDE.md

## Repo rules

- Unless running unattended (`SDD_UNATTENDED=1`), never change anything on Forgejo or GitHub (creating/closing/commenting on issues or PRs, pushing branches, merging, etc.) without checking with the user first, even if a skill would normally do it automatically.
- Use test-driven development (TDD) for new code: write the test first, confirm it fails, implement the minimum to make it pass, then refactor.
- Tests use Vitest + Vue Test Utils and live in `tests/`. While iterating, run only the affected files (`npx vitest run tests/a.test.js`); before committing, run the full gate: `npm test && npm run build`.
- Don't sit waiting for CI (`.forgejo/workflows/ci.yml` on Forgejo) to finish. Get the gate green locally before pushing, carry on, and check the CI result afterwards.

## Conventions

- Vue single-file components (`.vue`) put their blocks in this order: `<template>`, then `<script>`, then `<style>`.
- Projects live in `src/projects/<id>/` (`project.js` + optional `privacy.md`); see README.md.

## Workflow skills

Features move through the shared `sdd-*` skills (`/sdd-plan` → `/sdd-build` → `/sdd-review` → `/sdd-address` or `/sdd-triage` → `/sdd-learn`), configured in `.claude/sdd.md`. Specs live at `feature/<slug>/spec.md`, architecture decisions in `adr/`, and project-wide lessons in `LESSONS.md`. UI changes meet the design floor in `.claude/skills/hallmark/SKILL.md`. Issues and PRs live on the home server's Forgejo (`DHolden24/personalSite`), which push-mirrors to GitHub.
