# Publishing Shotcraft

How Shotcraft is released to npm and how `@shotcraft/web` is deployed
to Azure. The one-time setup below is done. It stays as the record of
how it was done, and as the steps for adding a package. A release is a
dispatch of `release.yml` (see [Releasing](#releasing)).

## One-time setup

### 1. The `@shotcraft` npm scope (done)

The npm org `shotcraft` exists, and the seven first-party templates
(`@shotcraft/template-*`) publish under it. `@shotcraft/web` is private
and never published. The bare `shotcraft` package (the CLI +
programmatic API) publishes to the registry root and doesn't need the
scope. A new package also needs its own trusted publisher (see
[3](#3-wire-up-npm-publish-credentials)).

### 2. The GitHub repo (done)

`miopea/shotcraft` is public, with `https://shotcraft.bfgsolutions.net`
as its homepage.

### 3. Wire up npm publish credentials

`release.yml` publishes through `changeset publish`, which runs
`pnpm publish` for each package. It authenticates with npm **trusted
publishing** (OIDC): for each package, pnpm exchanges the job's GitHub
OIDC token (`id-token: write`) for a short-lived npm token. The
workflow passes no npm token, so there is nothing to rotate and nothing
to fall back to.

Releases up to and including 0.1.4 published with an `NPM_TOKEN`
granular token. npm removes direct publishing with granular tokens in
**January 2027**
([about access tokens](https://docs.npmjs.com/about-access-tokens)).

Each of the eight packages needs a trusted publisher on npmjs.com that
names this repo and workflow. The account that owns the packages sets
them up once:

1. **Turn on two-factor authentication** for that npm account.
   `npm trust` refuses to run without account-level 2FA
   ([npm trust](https://docs.npmjs.com/cli/v11/commands/npm-trust)).
2. With npm 11.15.0 or later, logged in interactively (a token with
   "Bypass 2FA" doesn't work for `npm trust`), register the workflow
   for all eight packages. The first command asks for a 2FA code. Its
   prompt offers to skip 2FA for the next 5 minutes, which covers the
   rest of the loop:

   ```bash
   for p in shotcraft \
     @shotcraft/template-app-store-iphone @shotcraft/template-app-store-ipad \
     @shotcraft/template-play-store-phone @shotcraft/template-play-store-tablet \
     @shotcraft/template-readme-hero @shotcraft/template-social-og-card \
     @shotcraft/template-desktop-hero; do
     npm trust github "$p" --file release.yml --repo miopea/shotcraft --allow-publish -y
     npm trust list "$p"
   done
   ```

   - `--allow-publish` is required. Configs created after 3 Sep 2026
     allow only `npm stage publish` by default, and `changeset publish`
     publishes directly.
   - The fields are case-sensitive and must stay true: the workflow is
     `.github/workflows/release.yml`, the repo is `miopea/shotcraft`, and
     each package's `repository.url` is
     `https://github.com/miopea/shotcraft.git`. Renaming the workflow
     breaks publishing.

3. **Release within 2 days.** A new config expires if its first
   successful publish doesn't happen within 2 days, and an expired one
   can't be used or edited. Delete it and create a new one
   ([trusted publishers](https://docs.npmjs.com/trusted-publishers)).

**When a publish fails**, each package whose trusted publisher is
missing, expired or mismatched fails with
`E404 Not Found - PUT https://registry.npmjs.org/<pkg>`. The exchange
happens per package, so the others still publish. npm answers 404,
not 401, for a rejected publish credential.
pnpm's reason never reaches the run log, because `changeset publish`
runs `pnpm publish --json`, which swallows the `Skipped OIDC` warning.
Look for a missing, expired or mismatched config with
`npm trust list <pkg>`.

**To check who published a version**, run
`npm view shotcraft@<version> _npmUser`. A trusted publish shows
`GitHub Actions` rather than an account name, as all 8 packages did in
the 0.1.5 release (run 46683059130). An account name means a token.

### 4. `shotcraft.dev` (not set up)

Nothing needs this domain yet. The hosted companion is served at
`https://shotcraft.bfgsolutions.net`, and GitHub renders the docs, so
there is no docs site to host. `shotcraft-web` does not serve
`shotcraft.dev`. If it is bought, bind it to `shotcraft-web` the way the
[current custom domain](#custom-domain-cloudflare-managed) is bound.

### 5. Confirm the lockfile reflects the workspace

After cloning fresh and running `pnpm install`, `git status` should be
clean. CI uses `--frozen-lockfile`; a drifted lockfile fails the build.

## Releasing

Once the prerequisites are in place, a release is one manual step:
dispatching `release.yml`. The workflow does the rest.

### Adding a Changeset

Every PR that bumps a package version needs a Changeset entry. Run:

```bash
pnpm changeset
```

The interactive prompt asks which packages changed and at what level
(major / minor / patch). It writes a Markdown file under `.changeset/`
that you commit alongside your code change.

```markdown
---
"shotcraft": minor
"@shotcraft/template-app-store-iphone": patch
---

Brief explanation of what changed and why.
```

### How a release ships

1. **PR merges to `main`** carrying queued Changeset files. Nothing
   publishes yet. `release.yml` is `workflow_dispatch` only, so a push
   to `main` never runs it.
2. **Dispatch `release.yml`** from the Actions tab (Release → Run
   workflow) or with `gh workflow run release.yml`. The
   `changesets/action@v1` step:
   - If unreleased Changesets exist: opens (or updates) a PR titled
     "release: version packages" that bumps versions, deletes the
     consumed `.changeset/*.md` files, and updates each package's
     `CHANGELOG.md`.
   - Otherwise, runs `pnpm release` (which invokes
     `changeset publish`) — actually publishing the bumped versions
     to npm, creating GitHub Releases, and tagging the commit.
3. **Maintainer reviews and merges** the "release: version packages"
   PR. Merging it doesn't publish. **Dispatch `release.yml` again**.
   This run finds no unreleased Changesets, so it publishes.

You can skip the version PR. Run `pnpm changeset version` locally,
commit its output in an ordinary PR, and merge that. One dispatch then
publishes. Releases 0.1.3 and 0.1.4 shipped this way.

### Dry-run a publish locally

```bash
pnpm changeset version          # apply pending bumps locally (don't commit)
pnpm changeset publish --dry-run
```

The dry-run prints which packages would publish, at which versions,
without actually pushing to npm. Use this before merging a release PR
when the changes are non-trivial.

> **Tip**: if `--dry-run` reports zero packages to publish, it usually
> means `pnpm changeset version` was a no-op (no consumed Changesets) —
> check that `.changeset/*.md` files exist before bumping.

### First-release version numbers

Verified on the Phase 7 v0.1 launch — running `pnpm changeset version`
against the queued v0.1 changesets produces:

| Package                                 | Bump                | Version |
| --------------------------------------- | ------------------- | ------- |
| `shotcraft`                             | minor (× 2) + patch | 0.1.0   |
| `@shotcraft/template-app-store-iphone`  | minor + patch       | 1.0.0   |
| `@shotcraft/template-app-store-ipad`    | minor + patch       | 1.0.0   |
| `@shotcraft/template-play-store-phone`  | minor + patch       | 1.0.0   |
| `@shotcraft/template-play-store-tablet` | minor + patch       | 1.0.0   |
| `@shotcraft/template-readme-hero`       | minor + patch       | 1.0.0   |
| `@shotcraft/template-social-og-card`    | minor + patch       | 1.0.0   |
| `@shotcraft/template-desktop-hero`      | minor + patch       | 1.0.0   |

The templates land at 1.0.0 because Changesets treats packages
previously at `0.0.0` as "unreleased" and bumps them past 0.x on the
first publish. That's an appropriate signal: the template _contract_
is stable (everything in
[`packages/core/src/template/types.ts`](./packages/core/src/template/types.ts)
ships v1), even while the surrounding `shotcraft` API is still v0.1.

If you want a template to come out at `0.1.0` instead, set its
`package.json` `version` to `0.0.1` before running
`changeset version` — Changesets treats any non-zero start as a
standard semver bump.

### Provenance

**Every version from `shotcraft` 0.1.4 on carries an npm provenance
attestation**, and so does every template version released with it
(1.1.5 / 1.0.5). Versions up to and including 0.1.3 have none.

`changeset publish` publishes with `pnpm publish`, and pnpm ignores
`publishConfig.provenance` in `package.json` (only npm's own CLI reads
it). pnpm turns provenance on in just two cases:

- its own config sets it
- a trusted-publishing (OIDC) exchange succeeds

Releases through 0.1.3 used the token, and no config set it.

`release.yml` therefore sets `PNPM_CONFIG_PROVENANCE: "true"` on the
changesets step. With the job's `id-token: write` permission, pnpm
signs a provenance statement through Sigstore using the job's GitHub
OIDC token. `NPM_CONFIG_PROVENANCE` does not work, because pnpm 11
ignores it.

The 0.1.4 release (run 43493578099, 2026-11-13) proved this on the
token route: all eight packages carry the attestation, and
`npm audit signatures` counts them as verified. The 0.1.5 release (run
46683059130, 2026-12-01) was the first through trusted publishing
(see [3](#3-wire-up-npm-publish-credentials)), and all eight packages
carry the attestation there too. Check each published version:

```bash
npm view shotcraft@<version> dist.attestations.provenance.predicateType
# expect: https://slsa.dev/provenance/v1
```

`npm audit signatures`, run in a project that installs the packages,
counts them under "verified attestations". For a few minutes after a
publish, both checks can return 404 while the registry catches up, so
wait and re-run before treating that as a missing attestation.

All eight publishable packages (`shotcraft` + the seven
`@shotcraft/template-*`) still ship
`publishConfig: { access: "public", provenance: true }`:

- `access: public` is required for the `@shotcraft/*` scoped packages.
  Without it npm defaults scoped packages to `restricted` (private), and
  the publish fails.
- `provenance: true` only matters if someone publishes with `npm publish`.

`@shotcraft/web` is `private: true`. It is deployed, not published to npm.

## Azure deployment (current)

> **Docs are plain Markdown rendered on GitHub; there is no docs site.**
> Phase 6 scrapped the Astro/Starlight site. The only deployable surface
> is `@shotcraft/web` → App Service, live at
> https://shotcraft.bfgsolutions.net. The `shotcraft-docs` Static Web App
> left over from that site still exists, and nothing deploys to it.

These are in the operator's `bfg-solutions` resource group (eastus2).
`shotcraft-web` also serves the custom domain
`https://shotcraft.bfgsolutions.net`.

| Resource             | Type                        | URL                                                    |
| -------------------- | --------------------------- | ------------------------------------------------------ |
| `bfg-solutions-plan` | App Service Plan (B2 Linux) | — (hosts shotcraft-web)                                |
| `shotcraft-web`      | App Service Linux           | https://shotcraft-web.azurewebsites.net                |
| `shotcraft-docs`     | Static Web App              | https://ambitious-sand-0f2523b0f.7.azurestaticapps.net |

`SHOTCRAFT_LIVE_DEMO` is **on** in production: `shotcraft-web` sets it,
and `/api/health` reports `liveDemoEnabled: true`. The deploy ships
Playwright's Chromium in the bundle for it. Without the setting, the
live-demo endpoints return 403 with a "run locally" pointer.

### How they were created

```bash
# App Service Plan + Web App
az appservice plan create \
  -g bfg-solutions -n bfg-solutions-plan \
  --is-linux --sku B1 --location eastus2

az webapp create \
  -g bfg-solutions -n shotcraft-web \
  -p bfg-solutions-plan --runtime "NODE:22-lts"

az webapp config set \
  -g bfg-solutions -n shotcraft-web \
  --startup-file "node server/dist/index.js"

az webapp config appsettings set \
  -g bfg-solutions -n shotcraft-web \
  --settings NODE_ENV=production \
             WEBSITE_NODE_DEFAULT_VERSION=22 \
             SCM_DO_BUILD_DURING_DEPLOYMENT=false
```

Two of these settings have changed since: the plan is now B2, and the
startup command is `bash startup.sh`, which the deploy ships.

### Manual deploy

There is no maintained hand-run sequence. To redeploy `main` without a
code change, dispatch the workflow:

```bash
gh workflow run deploy-azure.yml --repo miopea/shotcraft --ref main
```

Its "Stage deploy bundle" step is the reference for what the bundle
needs:

- the server and client builds
- `startup.sh` and the fonts
- each template's wrapper assets
- `express` and `playwright`
- Playwright's Chromium

### Automated deploy (GitHub Actions)

[`.github/workflows/deploy-azure.yml`](./.github/workflows/deploy-azure.yml)
deploys `@shotcraft/web` to `shotcraft-web` on every push to `main`, and
on manual dispatch. It has no paths filter, so a docs-only merge
redeploys too. Nothing deploys the `shotcraft-docs` Static Web App.

Azure auth is OIDC federation, with no stored credential. The
`shotcraft-deploy` app registration trusts
`repo:miopea/shotcraft:ref:refs/heads/main` and holds Website
Contributor on `shotcraft-web` only. The workflow reads three repo
secrets, which hold identifiers rather than credentials:
`AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_SUBSCRIPTION_ID`. It
needs no publish profile and no Static Web Apps token.

### Custom domain (Cloudflare-managed)

`bfgsolutions.net` DNS lives at Cloudflare, and `shotcraft-web` serves
`shotcraft.bfgsolutions.net`. Three things make that work:

- a `CNAME` record from `shotcraft` to `shotcraft-web.azurewebsites.net`,
  set to DNS only (not proxied), so Azure terminates TLS
- a `TXT` record at `asuid.shotcraft`, which App Service uses to verify
  the domain
- the hostname bound on `shotcraft-web`, with SNI TLS

Don't point this name at the `shotcraft-docs` Static Web App. That
takes the live companion offline.

## Status

| Prerequisite                          | Status                    |
| ------------------------------------- | ------------------------- |
| `@shotcraft` npm scope                | ✅ In use (7 templates)   |
| `miopea/shotcraft` GitHub repo        | ✅ Public                 |
| npm trusted publishers (8 packages)   | ✅ Valid since 0.1.5      |
| `shotcraft.dev` domain                | 🟡 Operator action        |
| `release.yml` workflow                | ✅ Wired                  |
| `ci.yml` workflow                     | ✅ Wired                  |
| `deploy-azure.yml` workflow           | ✅ Wired                  |
| Changesets configured                 | ✅ Wired                  |
| `publishConfig` on packages           | ✅ Wired                  |
| `bfg-solutions-plan` App Service Plan | ✅ Provisioned            |
| `shotcraft-web` App Service           | ✅ Live + deployed        |
| `shotcraft-docs` Static Web App       | ⚪ Legacy, unused         |
| `shotcraft.bfgsolutions.net` CNAME    | ✅ → `shotcraft-web`      |
| `AZURE_*` GitHub secrets              | ✅ Set (OIDC identifiers) |
