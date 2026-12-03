# Obsidian Plugin Template

[![Build](https://github.com/notuntoward/obsidian-plugin-template/actions/workflows/build.yml/badge.svg)](https://github.com/notuntoward/obsidian-plugin-template/actions/workflows/build.yml)
[![CodeQL](https://github.com/notuntoward/obsidian-plugin-template/actions/workflows/codeql.yml/badge.svg)](https://github.com/notuntoward/obsidian-plugin-template/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://github.com/notuntoward/obsidian-plugin-template/actions/workflows/scorecard.yml/badge.svg)](https://github.com/notuntoward/obsidian-plugin-template/actions/workflows/scorecard.yml)

A starting point for a new Obsidian plugin that ships with the same automated
code-quality checks as a mature plugin: ESLint, Prettier, TypeScript type
checking, unit tests (Vitest), browser tests (Playwright), CodeQL static
analysis, OpenSSF Scorecard, Dependabot, and a release workflow.

This template contains **no plugin logic** — only the tooling and a minimal
`src/main.ts` skeleton. Replace it with your own code.

## Use this template

1. Click **Use this template → Create a new repository** on GitHub. Use `main`, not `master`, as the initial/default branch; verify it after cloning. Create `commons-adoption` from `main` and continue development there during commons adoption.
2. Update the per-plugin placeholders (account-level values are already filled in):
   - `manifest.json`: `id`, `name`, `description` (`author`/`authorUrl` are pre-filled with your account).
   - `package.json`: `name`, `description` (`author` is pre-filled).
   - `README.md` / `SECURITY.md`: update the repo name in the URLs (the account is pre-filled).
   - `.github/enable-branch-protection.{ps1,sh}`: `$REPO` (and `$OWNER` only if different) — see below.
3. Install dependencies: `npm install`
4. Start developing: `npm run dev`

## AI-assisted Obsidian development

For vault operations and plugin debugging, use the shared `obsidian-cli` agent
skill when available. It is installed personally at `~/.agents/skills/obsidian-cli`
by [kilo-dotfiles](https://github.com/notuntoward/kilo-dotfiles), not bundled
with this template. It loads on demand in compatible harnesses. Follow this
repository's instructions and any applicable global safeguards for builds,
vault targeting, and Windows Git Bash.

For collaborators or cloud agents without that personal setup, the
[official Obsidian skills](https://github.com/obsidianmd/obsidian-skills) are
an optional reference. Install or copy a skill into a repository only when its
users need it; do not duplicate the whole collection in every plugin.

The accepted evidence-first testing procedure is included in the template's
root `AGENTS.md`; Copilot/Gemini pointer files load that same source. On the
first green-test/real-app disagreement, gather bounded evidence, reproduce the
observed condition and verify the actual result rather than guessing another
fix. Use disposable profiles/vaults for automated app regressions, not user
data. No shared real-Obsidian runner is bundled by this documentation update.

## What's checked

| Check | How | Runs on |
| --- | --- | --- |
| Lint (ESLint + obsidianmd rules) | `npm run lint` | every push/PR |
| Type check (tsc) + bundle (esbuild) | `npm run build` | every push/PR |
| Unit tests (Vitest) | `npm run test:run` | your CI / local |
| Browser tests (Playwright) | `npm run test:browser` | local (after `npx playwright install chromium`) |
| CodeQL (SAST) | `codeql.yml` | push/PR + weekly |
| OpenSSF Scorecard | `scorecard.yml` | push/PR + weekly |
| Dependency updates | Dependabot | monthly |
| Release build | `release.yml` | on version tags |

## Repository settings, branch protection, and auto-merge

Repository settings are **not** copied when you create a new repository from
this template — they must be configured once after creating the repo.

This template includes a setup script that:
1. Enables branch protection on `main` (blocks force-pushes and deletion,
   requires the "ESLint and build" status check, and requires 1 review for
   OpenSSF Scorecard compliance).
2. Enables native repository auto-merge (`allow_auto_merge`).
3. Grants GitHub Actions permission to approve pull requests so Dependabot patch
   and minor updates can automatically merge after passing CI.

Set `$REPO` (and `$OWNER` only if different) at the top of the script for your
platform, then run it (requires `gh` authenticated via `gh auth login`):

- **Windows (Git Bash), macOS, Linux:**

  ```bash
  bash .github/enable-branch-protection.sh
  ```

The `.ps1` variant exists for Windows users who prefer PowerShell; agents and
automation should use the bash script from Git Bash.

Both scripts require write access to the repo. Admins are not restricted, so
you can still direct-push or force-push when needed. Re-running is idempotent.

## Scripts

- `npm run dev` — watch and rebuild `main.js` with esbuild.
- `npm run lint` — ESLint with zero-warning policy.
- `npm run build` — local checks + unit tests + production bundle.
- `npm run format` — Prettier write over `src`.
- `npm run test:run` — Vitest unit/integration suite.
- `npm run test:browser` — Playwright browser regression suite.

## Releasing

1. Bump the version: `npm version patch` (or `minor`/`major`). This updates
   `manifest.json` and `versions.json` via `version-bump.mjs`.
2. Push the tag: `git push && git push --tags`. The `release.yml` workflow
   builds the plugin and drafts a GitHub release containing `main.js`,
   `manifest.json`, and `styles.css`.
