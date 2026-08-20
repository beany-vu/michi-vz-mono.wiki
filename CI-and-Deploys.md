# CI and deploys

Four workflows, all on a single self-hosted runner. Because one runner
serializes every job, each workflow sets a timeout and cancels superseded runs of
the same ref.

| Workflow | Trigger | Does |
| --- | --- | --- |
| `ci.yml` | Push to `main`, pull request, manual | build, typecheck, lint, format check, test, playground |
| `deploy-docs.yml` | Push to `main` touching docs or a package docs depends on, manual | Netlify deploy, behind a manual approval |
| `release.yml` | Manual only | Changesets version pull request, then npm publish |
| `github-releases.yml` | Manual | GitHub release entries |

## CI

Node 20, pnpm 9.15.0, `--frozen-lockfile`. The full gate:

```bash
pnpm build && pnpm typecheck && pnpm lint && pnpm format:check && pnpm test
pnpm exec playwright install chromium
pnpm verify:playground
```

`lint` and `format:check` are real gates, backed by a flat `eslint.config.mjs`,
Prettier, and a husky plus lint-staged pre-commit hook.

The runner has no passwordless sudo, so Playwright installs the browser binary
only, not its system libraries. If the launch step fails on missing libs, the
host needs a one-time `sudo pnpm exec playwright install-deps chromium`.

## Docs deploy

Pushes to `main` that touch `apps/docs` or `core`, `wc`, `examples`, `insights`,
`devtools`, or the lockfile, fire a run that pauses on the `docs-production`
environment and waits for a one-click approve. Nothing reaches Netlify without
that approval; ignore a run and it expires.

Requires `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID`.

The manual fallback, which costs zero Netlify build minutes:

```bash
pnpm --filter "docs..." build
pnpm deploy:docs            # netlify deploy --prod, prebuilt
```

Netlify must build with `pnpm --filter "docs..."` so workspace dependencies build
first.
