# personalSite

Darren Holden's personal site: a list of projects, with a page for each project and its privacy policy. It's a static site built with [Vue](https://vuejs.org), [Vue Router](https://router.vuejs.org), [Naive UI](https://www.naiveui.com) and [Vite](https://vite.dev). There is no backend.

## Development

```sh
npm install
npm run dev       # dev server with hot reload
npm run build     # production build into dist/
npm run preview   # serve the production build locally
```

## Adding a project

Create a folder in `src/projects/` named after the project. The folder name becomes its URL (`/projects/<folder>`).

```
src/projects/<id>/
  project.js     Metadata: name, icon (an imported image), tagline, description, status, links, ...
  privacy.md     Optional privacy policy, served at /projects/<id>/privacy
```

Copy `src/projects/liechtenoter/project.js` as a starting point. The project is picked up automatically, with no other files to edit.

A project can set an optional `theme` so its page and privacy policy match the app: a `font` (import its CSS in `project.js`), a body `fontSize`, and `light` and `dark` palettes of `page`, `surface` (chips), `rule` (outlines, such as around screenshots), `text`, `textSoft` and `accent`. `tests/projectTheme.test.js` checks every text colour is at least 4.5:1 against its background. Without a `theme`, the project uses the site's look.

## Structure

```
index.html              Vite entry page
vite.config.js          Build config, including the clean-URL plugin
src/
  main.js               App bootstrap
  App.vue               Page shell: header, theme toggle, router view
  router.js             Routes
  site.js               Owner name, tagline and links
  projects.js           Loads everything in src/projects/
  pageTitle.js          Sets the browser tab title per page
  views/                One component per page
  components/           Shared components
  projects/             One folder per project
tests/                  Vitest tests
public/                 Files copied to the site as-is (favicon, images)
```

## URLs and hosting

Routes use real paths (`/projects/liechtenoter/privacy`), not `#` URLs. A static host only serves files that exist, so the build copies `index.html` into a folder for every project route, plus a `404.html` for anything else. Every real page therefore returns HTTP 200, which matters for links like the Google Play privacy policy URL.

The site isn't published yet. `.github/workflows/deploy.yml` deploys to GitHub Pages, but only when run by hand from the Actions tab. To go live, enable Pages in the repo settings (**Source**: **GitHub Actions**) and add a `push` trigger on `main` back to the workflow. The workflow works out the base path itself (`/personalSite/` on github.io, or `/` with a custom domain).

## Tests

```sh
npm test          # run once (Vitest + Vue Test Utils, files in tests/)
npm run test:watch
```

`tests/mountAt.js` mounts the whole app at a URL, which is the easiest way to test a page. CI (`.github/workflows/ci.yml`) runs the tests and the build on every PR and push to `main`, and so does its copy `.forgejo/workflows/ci.yml` on the home server's Forgejo Actions. Change both together.

## Claude Code skills

The feature workflow uses the shared `sdd-*` skills (`/sdd-plan` → `/sdd-build` → `/sdd-review` → `/sdd-address` or `/sdd-triage` → `/sdd-learn`, plus `/sdd-persona-assessment`), configured in `.claude/sdd.md`. Issues and PRs live on the home server's Forgejo. `.claude/skills/` holds the `/ponytail` family and `/hallmark`, and `CLAUDE.md` has the repo rules the skills rely on.

`/hallmark` is a design floor adapted from [Hallmark](https://github.com/Nutlope/hallmark) (MIT): the rules a page must meet so it doesn't look generated, plus upstream's `sloplint` checker. `/sdd-build` and `/sdd-review` apply it to UI changes; `/hallmark audit <target>`, `polish` and `redesign` run it directly. Its browser checks need `puppeteer-core` and Chrome installed globally; without them only the static checks run.
