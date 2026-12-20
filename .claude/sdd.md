# SDD config

Project specifics for the shared `sdd-*` skills (source: `~/git/agentSkills`). Every skill reads this whole file before it starts, so keep each section short.

## Project
- GitHub repo: DHolden24/personalSite
- Main branch: main
- ADR deciders: DHolden24

## Tracker
- Host: forgejo
- Repo: DHolden24/personalSite
- URL: http://10.0.0.139:3000
- Checks: forgejo

## Mode
- Mode: standard
- Protected paths: none

## Check gate
Must be clean before every commit and for a PASS review. Same steps CI runs (`.forgejo/workflows/ci.yml`).
```bash
npm test && npm run build
```
- While iterating, run only the affected files: `npx vitest run tests/a.test.js`
- Run a single test (TDD red step): `npx vitest run tests/<file>.test.js -t "<test name>"`

## Layout
- Source: `src/` (`views/` one component per page, `components/`, `projects/<id>/` with `project.js` and optional `privacy.md`, `router.js`, `site.js`); build config and the clean-URL plugin in `vite.config.js`; static files in `public/`
- Tests: `tests/` (Vitest + Vue Test Utils on happy-dom; `mountAt.js` mounts the app at a route)
- Docs `/sdd-learn` may update when a convention, the stack, or the workflow changes: `README.md`, `CLAUDE.md`

## Labels
- Blocked: none
- Child issue: none

## Triage
- User: DHolden24
- Bot: forgejo-bot (its issues, such as review follow-ups, are triaged like the user's)

## GitHub Actions
- Comment triggers: no

## Build notes
- Vue 3 single-file components put their blocks in this order: `<template>`, `<script>`, `<style>`.
- A new project is a folder in `src/projects/`; nothing else needs editing. A project `theme` must keep every text colour at 4.5:1 or better (`tests/projectTheme.test.js`).
- UI changes meet the design floor in `.claude/skills/hallmark/SKILL.md`.

## Spec hints
- Constraints: static site with no backend; every route must build to a real page that returns HTTP 200 (`staticRoutes` in `vite.config.js`); light and dark themes
- API / interface changes: routes, `project.js` fields and `theme` options, component props
- Test seams: the app mounted at a route (`tests/mountAt.js`), `src/projects.js` and `src/projectTheme.js`

## Review
### Testing: also check
- Nothing extra.

### DevOps: check
- `.forgejo/workflows/ci.yml` still runs and weakens nothing; `deploy.yml` (GitHub Pages) still builds.
- `vite.config.js`: base path and the `staticRoutes` plugin still produce a page per route.
- New dependencies in `package.json`: needed, licence acceptable, lockfile updated, bundle-size cost noted.
- No secrets or credentials.
- If no DevOps surface: "N/A — no workflow, build or dependency changes."

### Security: check
- Everything in `src/` and `public/` ships publicly: no secrets or private data.
- `v-html` renders only trusted repo content; new third-party scripts, CDNs or network calls; external links.
- Privacy-policy text still accurate for the app it describes.
- For docs-only or pure-logic diffs: "N/A."

### Extra passes
#### UI/UX and design floor
- Trigger: the diff touches `src/` views, components or styles, or the spec lists UI acceptance criteria.
- Check: behaviour matches the spec; accessible names on interactive elements and alt text on images; no hardcoded colours that break dark or light theme (prefer Naive UI theme values); layout at phone widths; page titles set through `usePageTitle`.
- Design floor: run `node .claude/skills/hallmark/scripts/sloplint.mjs <changed .vue/.css files> --genre editorial`, dismiss the gates in `.claude/skills/hallmark/references/gates.md` § Not applicable, and walk the Floor in `.claude/skills/hallmark/SKILL.md` for the judged gates. Any Floor finding is blocking; Reflex findings are advisory.
- If no surface: "N/A — no UI changes."

## Persona panel
- Product: Darren Holden's personal site: a list of projects, a page per project, and each app's privacy policy
- Personas are: visitors to a developer's personal and project site
- How a persona "tries" it: browsing the built site (`npm run build && npm run preview`), on the home page or deep-linked to a project or policy
- Survey focus: every route and project page, privacy policies, owner links, dark mode, page titles; static hosting limits (no contact form, search or analytics)
- Vary personas across:
  - **Why they arrived**: app-store reviewer checking a policy URL, app user checking their data, prospective user, recruiter, fellow developer, potential collaborator, club member, someone following a GitHub link
  - **Device and context**: phone on a slow connection, desktop, tablet; home page or deep link
  - **Domain familiarity**: from knows the projects' domains (e.g. HEMA for Liechtenoter) to never heard of them
  - **Technical comfort**: from developer to non-technical
  - **Accessibility**: include a screen-reader user, someone who needs larger text, and someone who prefers dark mode
  - **Known limits**: include a few whose goal hits a real gap, e.g. wants to contact the developer or a store link that isn't there
- Bio ends with: why they're visiting and what they need from the site
- Name rule: fictional names; never real, identifiable people
