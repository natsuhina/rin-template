# AGENTS.md — `openRin/rin-template`

5-file zero-code starter template for deploying an OpenRin blog on Cloudflare Workers + D1 + Queues via a single `@openrin/preset-blog` dependency.

## Repository Layout & Commands

- Core files: `package.json`, `rin.config.ts`, `wrangler.jsonc`, `.github/workflows/deploy.yml` (thin caller), `.github/workflows/deploy-reusable.yml` (reusable workflow pinned at `@v1`), `.gitignore` (plus `README.md`, `README_zh_CN.md`, `AGENTS.md`). Keep the template minimal — never add custom application source files or extra non-essential workflows.
- `bun run`: `dev` (`openrin dev`), `build` (`openrin build`), `sync` (`openrin sync`), `deploy` (`openrin deploy`), `typecheck` (checks `rin.config.ts` via `tsc --noEmit`).

## Lockfile-Free Channel Upgrade Policy

- Keep this repository strictly lockfile-free: `bun.lock` and `bun.lockb` are gitignored and MUST NEVER be committed.
- `package.json` declares `"@openrin/preset-blog": "latest"`; at deploy time `.github/workflows/deploy.yml` calls `openRin/rin-template/.github/workflows/deploy-reusable.yml@v1`, which rewrites the spec to the resolved channel/version, deletes any `bun.lock`, and runs `bun install --no-cache` so template forks upgrade cleanly without upstream merges.

## Reusable Workflow & Floating `v1` Tag Policy

- `.github/workflows/deploy.yml` MUST remain a thin caller invoking `openRin/rin-template/.github/workflows/deploy-reusable.yml@v1` with explicit `secrets:` forwarding (`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`). NEVER use `secrets: inherit`, because GitHub Actions only inherits secrets within the same organization/user and silently drops them for cross-org downstream callers created from this template.
- Whenever `.github/workflows/deploy-reusable.yml` changes on `main`, you MUST move and force-push the floating `v1` tag so downstream user repositories pick up the update and `main`'s own CI run resolves `@v1` to the new commit:
  ```bash
  git tag -f v1 && git push -f https://github.com/openRin/rin-template.git v1
  ```
  Push `v1` before (or together with) `main` so the triggered `Deploy OpenRin Blog` run immediately executes the updated reusable workflow.

## CI Guard (`openRin/rin-template`)

- `.github/workflows/deploy-reusable.yml` MUST preserve the `inputs.verify_only != true && github.repository != 'openRin/rin-template'` guard on deploy and post-deploy smoke test steps, and `.github/workflows/deploy.yml` MUST pass `verify_only: ${{ github.repository == 'openRin/rin-template' }}`.
- Pushes to `openRin/rin-template` itself run `bun run typecheck` and `bun run build` verification only and never attempt Cloudflare deployment.

## Branching & Release Governance

- Maintain a single default branch (`main`).
- 4 npm dist-tag channels are supported in `RIN_VERSION` / `workflow_dispatch`: `release` (maps to `latest`), `rc`, `alpha`, and `nightly`, plus exact semver pins (e.g. `1.0.0`, `1.0.1`).
- `dev` (`openRin/Rin` `main` branch) is source-only and never published to npm; when `RIN_VERSION=dev` is selected, CI emits an instability/backup warning and builds `@openrin/preset-blog` and all sibling `@openrin/*` blog packages directly from `openRin/Rin` `main` source tarballs (wired via `package.json` `overrides`). Removed channel `beta` MUST fail fast in CI with an actionable error.
- Commits: Conventional (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`).
- Keep `README.md` and `README_zh_CN.md` in sync whenever workflow inputs, variables, channels, or starter files change.

## Issue & PR Fix Protocol

When fixing `#N`:
1. Keep changes strictly localized to the starter template files and bilingual READMEs.
2. Verify with `bun run typecheck && bun run build` (and confirm `git status` stays lockfile-free with no `bun.lock`/`node_modules`/`.rin` tracked).
3. Commit with `Fixes #N`, push `main`, and watch GitHub Actions until `conclusion: "success"`.
4. Comment on `#N` in `en_US` with the fix summary, verification evidence, commit SHA, and CI run link.
