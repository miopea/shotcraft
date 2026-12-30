# CLAUDE.md — shotcraft

Open-source (MIT) npm tool that captures screenshots from a running web app
with Playwright and composites them into App Store, Play Store, README hero and
social-card images. The wedge is "captures from your live app": competing tools
(screenshots.pro, Bannerbear, Placid) need uploaded screenshots. Public repo
`miopea/shotcraft`.

`docs/project-notes.md` holds the layout, the stack, the v1 history and the
BudgetBug migration plan. **Check it before deriving a repo fact by hand.**

## What ships where

- **npm:** `shotcraft` (`packages/core`, the CLI and programmatic API) and the
  seven `@shotcraft/template-*` packages. All eight published in 0.1.5 through
  npm trusted publishing.
- **Azure:** `@shotcraft/web` (`packages/web`) is private and never goes to
  npm. It is the hosted companion: App Service `shotcraft-web`, resource group
  `bfg-solutions`, on the shared `bfg-solutions-plan`, served at
  `https://shotcraft.bfgsolutions.net`.
- The docs are plain Markdown under `docs/`, rendered by GitHub; there is no
  docs site. `shotcraft.dev` appears only in `PUBLISHING.md` as a domain to buy.

## Releasing to npm

- Every change to a published package adds a `.changeset/*.md`
  (`pnpm changeset`), and every breaking change to `defineConfig` or the
  `ShotcraftTemplate` contract needs one: no silent renames. `@shotcraft/web`
  and the two examples are in Changesets' `ignore` list; `scripts/release.mjs`
  bumps the web version from the commits since the last `release:` commit.
- `release.yml` is `workflow_dispatch` only, so a push never publishes. One
  dispatch opens the "release: version packages" PR; merging it publishes
  nothing; a second dispatch publishes. Or commit `pnpm changeset version`
  output in an ordinary PR and dispatch once. `PUBLISHING.md` has the detail.
- **Trusted publishing is configured per package** on npmjs.com against
  `.github/workflows/release.yml` and `miopea/shotcraft`, case-sensitive —
  renaming the workflow breaks publishing. A missing, expired or mismatched
  config fails that package with `E404 Not Found - PUT`, not 401, and
  `changeset publish` swallows pnpm's reason; check `npm trust list <pkg>`.
  `npm view shotcraft@<version> _npmUser` reads `GitHub Actions` for a trusted
  publish; an account name means a token was used.

## Deploying the web companion

`deploy-azure.yml` deploys `@shotcraft/web` on **every** push to `main` — there
is no paths filter, so a docs-only merge redeploys too. Azure auth is OIDC (app
registration `shotcraft-deploy`, Website Contributor on `shotcraft-web` only).

- The served SHA is `build` on `/api/health`, baked into
  `server/dist/build-info.json` rather than an app setting (writing a setting
  restarts the OLD package reporting the NEW SHA). The workflow does not check
  it after deploying, so read it yourself before calling a change deployed.
- The deploy runs on `ubuntu-24.04` on purpose: the Chromium shipped to App
  Service is the build Playwright picks for the runner's OS.
- The plan's `/home` is a shared 10 GiB; the deploy prunes Playwright builds it
  did not ship (`.github/scripts/prune-playwright-builds.sh`).
- The live demo (`POST /api/render-demo`) is off unless the App Service sets
  `SHOTCRAFT_LIVE_DEMO=1`; `SHOTCRAFT_LIVE_DEMO_TOKEN` optionally gates it.

## Rules

- **pnpm 11 only.** The workspace is `pnpm-workspace.yaml`, not a `workspaces`
  field, and is not npm-compatible. CI installs with `--frozen-lockfile`, so a
  drifted lockfile fails the build.
- **`setup(page)` is the only auth interface.** Users get the full Playwright
  `Page` and can drive any login themselves. `formLogin`, `apiLogin`,
  `injectSession` and `chain` (`packages/core/src/auth/`, exported from
  `shotcraft`) each return a `setup` function; a new helper does the same
  rather than adding an auth field to the config.
- **Template discovery lists, it does not load.** `shotcraft doctor` lists
  `@shotcraft/template-*`, `shotcraft-template-*` and
  `@scope/shotcraft-template-*` dependencies; only templates named in the
  config's `templates` are loaded. The contract is `ShotcraftTemplate` in
  `packages/core/src/template/types.ts`.
- **This is public.** The README is the marketing page and its hero image is
  made by Shotcraft, so keep it in step with the API. `examples/budgetbug/` is
  the first demo other developers see. No BudgetBug-isms or operator machine
  paths in shipped code.
- Commits use conventional prefixes (`feat:`, `fix:`, `chore:`, `docs:`,
  `refactor:`). Secrets are in 1Password vault `BFG`.

## Validation

`/verify` validates the change. CI on the pull request runs build, typecheck,
lint, `format:check` and the tests, with Playwright's Chromium installed.
`format:check` covers Markdown too (root `*.md`, `docs/**`, packages and
examples), so run Prettier on any doc you touch.
