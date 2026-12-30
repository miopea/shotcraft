# Publishing Shotcraft

Operator-side prerequisites to ship the v0.1 release to npm and to
deploy the docs site to shotcraft.dev. Most of these are one-time
setup; once they're done, releases happen via Changesets PRs that the
maintainer merges.

## One-time setup

### 1. Register the `@shotcraft` npm scope

The first-party templates (`@shotcraft/template-*`) and the hosted
companion (`@shotcraft/web`) all publish under the `@shotcraft` scope.
Without it, `pnpm changeset publish` will fail on the first
`@shotcraft/template-*` package.

```bash
# At https://www.npmjs.com/org/create — pick the free "Open Source" tier.
# The org name has to be `shotcraft`.
```

The bare `shotcraft` package (the CLI + programmatic API) doesn't need
the scope — it publishes to the registry root.

### 2. Create the GitHub repo

```bash
gh repo create miopea/shotcraft --public \
  --description "Capture your live app and ship App Store-ready screenshots, README hero images, and social cards in one command." \
  --homepage "https://shotcraft.dev"
git push -u origin main
```

The repo has commits queued for v0.1; the first push lands all of them.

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

### 4. Buy `shotcraft.dev`

Registers anywhere — Cloudflare and Porkbun are both fine. Add the
following DNS records once you've picked a host:

- **A**: `@` → host's IPv4
- **CNAME**: `www` → `@`

Then point Cloudflare Pages / Netlify / Azure Static Web Apps at
`docs/` with build command `pnpm --filter @shotcraft/docs build` and
output dir `docs/dist`.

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

> **Docs are plain markdown rendered on GitHub — there is NO separate
> docs site to build or deploy.** Phase 6 scrapped the Astro/Starlight
> docs site, so any `pnpm --filter @shotcraft/docs build` command and the
> `shotcraft-docs` Static Web App below are **legacy** and can be
> ignored. The only deployable surface is `@shotcraft/web` → App Service.
> The companion is live at https://shotcraft.bfgsolutions.net.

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

# Static Web App (free tier)
az staticwebapp create \
  -g bfg-solutions -n shotcraft-docs \
  --location eastus2 --sku Free
```

### Manual deploy (one-off)

```bash
# Docs → SWA
pnpm --filter @shotcraft/docs build
SWA_TOKEN=$(az staticwebapp secrets list \
  -g bfg-solutions -n shotcraft-docs \
  --query properties.apiKey -o tsv)
npx --yes @azure/static-web-apps-cli deploy docs/dist \
  --deployment-token "$SWA_TOKEN" --env production --no-use-keychain

# @shotcraft/web → App Service.
# App Service can't consume our pnpm workspace directly, so stage a
# self-contained bundle (server/dist + dist/client + minimal
# package.json + npm-installed node_modules), zip it, and push.
pnpm --filter @shotcraft/web build
DEPLOY=/tmp/shotcraft-web-deploy
rm -rf "$DEPLOY" && mkdir -p "$DEPLOY/server" "$DEPLOY/dist"
cp -r packages/web/server/dist  "$DEPLOY/server/dist"
cp -r packages/web/dist/client  "$DEPLOY/dist/client"
cat > "$DEPLOY/package.json" <<'EOF'
{
  "name": "shotcraft-web-deploy",
  "version": "0.0.0",
  "private": true,
  "type": "module",
  "main": "server/dist/index.js",
  "scripts": { "start": "node server/dist/index.js" },
  "dependencies": { "express": "^5.0.0" },
  "engines": { "node": ">=20" }
}
EOF
(cd "$DEPLOY" && npm install --omit=dev --silent)
(cd "$DEPLOY" && zip -rq /tmp/shotcraft-web.zip .)
az webapp deploy \
  -g bfg-solutions -n shotcraft-web \
  --src-path /tmp/shotcraft-web.zip --type zip
```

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

`bfgsolutions.net` DNS lives at Cloudflare. To put the docs site at
`shotcraft.bfgsolutions.net`:

1. **In Cloudflare**, add a `CNAME` record:
   - Name: `shotcraft`
   - Target: `ambitious-sand-0f2523b0f.7.azurestaticapps.net`
   - Proxy status: **DNS only** (Azure handles SSL).
2. **Then run**:
   ```bash
   az staticwebapp hostname set \
     -g bfg-solutions -n shotcraft-docs \
     --hostname shotcraft.bfgsolutions.net \
     --validation-method cname-delegation
   ```
3. SSL provisions automatically; takes ~5 minutes.

When `shotcraft.dev` is purchased, repeat the same flow against the new
apex (use `--validation-method dns-txt-token` for the apex via Azure DNS,
or keep CF and use `cname-delegation` for `www.shotcraft.dev`).

### Cloudflare Pages (alternative for docs)

If you ever decouple from Azure for the docs site, Cloudflare Pages
works fine — it has tighter Astro tooling. Keep this as a fallback,
not a primary plan, while the BFG/Azure setup is already paid for.

```bash
# In the Cloudflare dashboard:
# 1. Pages → Create a project → Connect to Git
# 2. Pick miopea/shotcraft, branch `main`
# 3. Build settings:
#    - Framework preset: Astro
#    - Build command: pnpm install && pnpm --filter @shotcraft/docs build
#    - Build output directory: docs/dist
#    - Environment variables:
#        NODE_VERSION=20
```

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
