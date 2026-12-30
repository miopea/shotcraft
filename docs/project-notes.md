# shotcraft — project notes

> Moved out of `CLAUDE.md` on 2026-08-04 and 2026-12-05 so it is read
> when relevant rather than loaded into every session.
> Protocol: `claude-team-config/docs/specs/prompt-ablation.md`.

Most of this describes code that can simply be read. It is kept for what
the source cannot show: the v1 history and the BudgetBug migration plan.
Deployment targets and access are in `CLAUDE.md`.

---

## Project Structure

```
shotcraft/                                  (repo root)
├── packages/
│   ├── core/                               → npm: shotcraft (CLI + programmatic API)
│   │   ├── src/cli/index.ts                # subcommand dispatch
│   │   ├── src/config/                     # defineConfig, type defs
│   │   ├── src/capture/                    # Playwright orchestration (Phase 2)
│   │   ├── src/render/                     # template runner (Phase 3)
│   │   ├── src/auth/                       # apiLogin, formLogin, injectSession, chain
│   │   ├── src/template/types.ts           # ShotcraftTemplate contract
│   │   └── src/index.ts                    # public exports
│   ├── web/                                → @shotcraft/web (hosted companion; private, deployed to Azure)
│   │   ├── server/src/                     # Express, mirrors BudgetBug pattern
│   │   └── client/src/                     # React + Vite
│   └── template-*/                         → 7 first-party templates (Phase 4 + desktop-hero)
├── examples/budgetbug/                     # reference config (Phase 5)
├── examples/shotcraft-docs/                # config that renders the README hero
├── fixtures/budgetbug/                     # raw captures used by template render tests
├── scripts/release.mjs                     # bumps @shotcraft/web, applies changesets
├── docs/                                   # Plain markdown docs (rendered on GitHub)
├── .changeset/                             # Changesets versioning
├── .github/workflows/                      # ci.yml, release.yml, deploy-azure.yml
├── pnpm-workspace.yaml
└── tsconfig.base.json                      # shared strict TS config
```

## Tech Stack

| Layer                | Choice                                            |
| -------------------- | ------------------------------------------------- |
| Language             | TypeScript ^5.6 strict                            |
| Package mgr          | pnpm 11 (workspaces)                              |
| Bundler (core)       | tsup → ESM only                                   |
| Bundler (web client) | Vite 5                                            |
| Runtime (web server) | Express 5 + tsx (dev) / tsc (prod)                |
| Tests                | Vitest 2                                          |
| Lint                 | ESLint 9 flat config + typescript-eslint          |
| Format               | Prettier 3                                        |
| Versioning           | Changesets                                        |
| Capture engine       | Playwright (Chromium only for v1)                 |
| Docs site            | Plain markdown under `docs/` (rendered on GitHub) |

## v1 history

All eight phases of the v1 plan shipped: repo skeleton; the capture engine
(`packages/core/src/capture/`); the render engine and the first template; six
more templates (app-store-ipad, play-store-phone, play-store-tablet,
readme-hero, social-og-card, desktop-hero); `examples/budgetbug/` driving the
real BudgetBug capture set; plain-Markdown docs (Astro Starlight was scrapped
for GitHub's own rendering); npm publish plumbing; and the hosted companion
with the templates gallery, config builder, Crawler, NDJSON-streamed Discover
and auto-detected form auth.

`shotcraft dev` and `shotcraft list` are parsed but not implemented. The CLI
reference is `docs/cli.md`.

## BudgetBug migration (not started)

Shotcraft has published, but as of 2026-12-05 BudgetBug still runs its own
capture scripts (`client/scripts/captureAppStoreScreenshots.ts`,
`renderAppStoreScreenshots.ts` and `appStoreScreenList.ts` are on its `main`).
The plan:

1. `examples/budgetbug/shotcraft.config.ts` is the canonical first demo.
2. BudgetBug removes `client/scripts/captureAppStoreScreenshots.ts`,
   `client/scripts/renderAppStoreScreenshots.ts`,
   `client/scripts/appStoreScreenList.ts`, `client/scripts/screenshot-templates/`
   and `server/src/routes/screenshotRaw.ts`, then adds `shotcraft.config.ts`
   and dev dependencies on `shotcraft`, `@shotcraft/template-app-store-iphone`
   and `@shotcraft/template-app-store-ipad`.
3. BudgetBug becomes Shotcraft's first real-world consumer, which is the
   credibility case for the open-source launch.
