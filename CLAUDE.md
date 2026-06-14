# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **webpack-cli** — the official Command Line Interface for webpack. It provides the
interface for webpack's options and commands (build, serve, watch, info, version, configtest,
help), plus a scaffolding tool for generating new webpack projects.

It is a **monorepo** managed with **npm workspaces** (`workspaces: ["./packages/*"]`), written in
**TypeScript**, tested with **Jest** (via `ts-jest`), and versioned/released with
**Changesets**. Requires **Node.js >= 20.9.0** and targets `webpack` 5.x as a peer dependency.

The root package (`webpack-cli-monorepo`) is `private` and not published; the publishable packages
live under `packages/`.

## Monorepo Layout

| Package | Path | Published name | Purpose |
| --- | --- | --- | --- |
| webpack-cli | `packages/webpack-cli` | `webpack-cli` | Main CLI logic. Defines commands (`build`/`bundle`/`b`, `serve`/`s`, `watch`/`w`, `info`/`i`, `version`/`v`, `configtest`/`t`, `help`/`h`), option parsing, config resolution. Entry: `src/index.ts` + `src/webpack-cli.ts`; bin: `bin/cli.js`. Built on `commander`. |
| create-webpack-app | `packages/create-webpack-app` | `create-webpack-app` | Project scaffolding tool (`npx create-webpack-app init`). ESM (`"type": "module"`). Uses `node-plop`, `ejs`, and `@inquirer/*` prompts. Templates in `templates/` (`init`, `loader`, `plugin`). Entry: `src/index.ts` + `src/plopfile.ts`; bin: `bin/cli.js`. |

Other top-level directories:
- `test/` — Jest integration tests, organized by command (`build/`, `serve/`, `watch/`, `info/`, `version/`, `configtest/`, `help/`, `api/`, `utils/`, `create-webpack-app/`, `external-command/`).
- `smoketests/` — Standalone smoke tests (run via Node, not Jest) that verify behavior when peer packages like `webpack`, `webpack-dev-server`, `webpack-bundle-analyzer` are missing.
- `scripts/` — Build/test helper scripts (`setup-build.js`, `setup-test.js`, `cleanup-test.js`, `global-setup.js`, `snapshot-resolver.js`, `update-docs.js`, `sync-changelogs.js`, `utils.js`).
- `.changeset/` — Changeset files + config for versioning and changelog generation.
- `.github/workflows/` — CI: `nodejs.yml` (lint + test matrix across OS/Node/webpack versions), `release.yml`, `update-docs.yml`, `dependency-review.yml`, `dependabot.yml`.

TypeScript uses project references (`tsconfig.json` references both packages) and a path alias
`@webpack-cli/*` → `./packages/*/src`.

## Essential Commands

Run from the repo root. The exact scripts are defined in the root `package.json`.

```bash
npm install            # Install dependencies (npm workspaces); use `npm ci` in CI
npm run build          # Build all packages: tsc --build (runs `clean` first via prebuild)
npm run watch          # Build in watch mode: tsc --build --watch
npm run clean          # Remove build output and *.tsbuildinfo

npm test               # Run the Jest test suite (alias: test:base). Runs build + lint first (pretest)
npm run test:base      # Run Jest directly (no build/lint): node --experimental-vm-modules ... jest --workerThreads
npm run test:coverage  # Jest under c8 coverage
npm run test:smoketests # Run the standalone smoke tests under c8

npm run lint           # lint:code (eslint) + lint:spellcheck (cspell)
npm run lint:code      # eslint --cache .
npm run lint:spellcheck # cspell over all files
npm run fix            # eslint --fix (alias for fix:code)

npm run fmt            # Prettier write (formats the repo)
npm run fmt:check      # Prettier check (no writes)
```

Note: `npm test` runs `pretest` first, which executes `npm run build && npm run lint`. To iterate
on tests quickly without a full build/lint, use `npm run test:base`.

Run a single test file or pattern (use `test:base` to skip the build/lint pretest):

```bash
npm run test:base -- test/build/basic/basic.test.js
npm run test:base -- -t "some test name"
npm run test:base -- -u   # update snapshots
```

## Testing

- **Framework:** Jest (`jest.config.js`), `testEnvironment: "node"`, `coverageProvider: "v8"`.
- TypeScript tests are transformed with **ts-jest** in ESM mode (`useESM: true`), which is why Jest
  is launched with `--experimental-vm-modules`.
- **Test file pattern:** files under `test/` matching `*.test.{js,cjs,mjs,ts,cts,mts}`.
- Custom Jest hooks live in `scripts/`: `global-setup.js` (globalSetup), `cleanup-test.js`
  (globalTeardown), `setup-test.js` (setupFilesAfterEach), `snapshot-resolver.js`.
- Tests are largely **integration/CLI tests** that exec the built CLI; build the project before
  running them directly (or rely on `npm test`'s pretest step).
- Coverage config: `.c8rc.json` / `.codecov.yml`; coverage collected from `packages/*/src/**/*.ts`.
- **Smoke tests** (`smoketests/`) are separate from Jest — plain Node scripts run via
  `npm run test:smoketests`, verifying graceful behavior when optional peer packages are absent.

## Linting & Formatting

- **ESLint** (`eslint.config.mjs`, flat config) extends `eslint-config-webpack`. Because this is a
  CLI, `no-console`, `strict`, and `n/no-process-exit` are turned off. `create-webpack-app` uses the
  `recommended-module` config (it is ESM).
- **Prettier** (`prettier.config.js`): `printWidth: 100`, `trailingComma: "all"`. `.prettierignore`
  controls excluded paths.
- **cspell** (`.cspell.json`) for spellchecking; part of `npm run lint`.
- **EditorConfig** (`.editorconfig`) enforces consistent formatting.

### Pre-commit hooks

Husky (`.husky/pre-commit`) runs **lint-staged**. Per `lint-staged.config.js`:
- All files: `prettier --write` + `cspell`.
- `*.{js,ts}`: `eslint --fix`.

## Code Conventions

- **TypeScript throughout** (`tsconfig.json`): `strict: true`, `target: ES2022`, `lib: es2023`,
  `module`/`moduleResolution: nodenext`, `isolatedModules`, `composite` project references,
  declaration output. Source lives in each package's `src/`, compiled to `lib/`.
- `webpack-cli` is CommonJS-style output consumed via `lib/index.js`; `create-webpack-app` is ESM
  (`"type": "module"`).
- Keep new code passing `npm run lint` and `npm run fmt:check`. Prefer the existing coding style.
- The `bin/` entry scripts (`bin/cli.js`) are the published CLI executables — they load the built
  `lib/`.

## Commit / PR Conventions

Follow `.github/CONTRIBUTING.md`:

- **Issue first:** For a new feature or non-trivial bugfix, open an issue before the PR.
- **Branching model:** Based on git-flow but using `main` as the base branch. Use prefixed branch
  names:
  - `feature/<the-new-feature>` for new features.
  - `bugfix/<the-fix>` for bug fixes.
- **Commit messages:** Write good, descriptive commit messages. Squash many commits into one where
  practical.
- **PRs:** Must include tests for every bugfix/feature. Use GitHub closing keywords (e.g.
  `Closes #123`) in the description. A **CLA** must be signed (EasyCLA bot) for first-time
  contributors; ensure your Git commit email matches your GitHub email.
- **Releases / changelogs:** Use **Changesets**. Add a changeset (`.changeset/*.md` with a
  `"package": major|minor|patch` header and a one-line summary) for any change that should appear in
  a package's changelog. `npm run version` runs `changeset version` + `sync-changelogs.js`;
  `npm run release` builds and runs `changeset publish`. Base branch for changesets is `main`.
- **CI** (`.github/workflows/nodejs.yml`) runs on PRs to `main`/`next`: a lint job (`npm ci` →
  `npm run build` → `npm run lint`) and a test matrix across OS, Node, webpack, and dev-server
  versions. Ensure `npm run build`, `npm run lint`, and `npm test` pass locally before pushing.

## Documentation

`OPTIONS.md`, `SERVE-OPTIONS-v4.md`, and `SERVE-OPTIONS-v5.md` are generated docs of CLI options.
Regenerate via `npm run update:docs` (script: `scripts/update-docs.js`), also wired into a GitHub
workflow.
