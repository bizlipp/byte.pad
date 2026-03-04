# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview
BytePad 3.0 is a client-side creative board/note-taking app (no backend). See `README.md` for full architecture details.

### Services
| Service | How to run | Notes |
|---|---|---|
| **Web App** (Next.js 13) | `yarn dev` or `cd apps/web && npx next dev` | Runs on `http://localhost:3000`. This is the primary surface. |
| **Vitest** (unit tests) | `yarn test` or `npx vitest run` | Runs from repo root. Storage tests pass; core tests have a pre-existing issue with compiled `.js` files alongside `.ts` sources in `packages/bytepad-core/src/`. |
| **Lint** | `cd apps/web && npx next lint` | Uses ESLint 8 + `eslint-config-next@13`. |

### Non-obvious gotchas
- **Node.js 20.x required** (`.nvmrc`). Node 22 breaks yarn and the engine check. Run `nvm use 20` before any commands.
- **Yarn 1.22.22** is the declared package manager but the root `package.json` has no `workspaces` field. Each package under `packages/` needs its own `npm install` for vitest to resolve their deps (eventemitter3, idb, uuid, etc.).
- The web app `apps/web/package.json` lists `@next/swc-win32-x64-msvc` (Windows-only). On Linux, use `npm install --force` in `apps/web` to skip the platform check.
- `apps/web` has a `postinstall` script (`scripts/copy-packages.js`) that copies the `packages/*` directories into `apps/web/node_modules/`. This runs automatically on `npm install`.
- The `Backup/` directory at repo root contains old copies of packages/tests. Vitest picks these up and they fail (missing deps). This is a pre-existing repo issue.
- ESLint config (`.eslintrc.json`) may not exist initially in `apps/web`; if `next lint` prompts interactively, create `apps/web/.eslintrc.json` with `{"extends": "next/core-web-vitals"}`.
- Webpack warnings about `bufferutil`, `utf-8-validate`, and `canvas` during dev server compilation are expected and harmless (optional peer deps of jsdom via isomorphic-dompurify).
