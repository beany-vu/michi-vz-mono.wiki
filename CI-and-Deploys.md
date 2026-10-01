# CI and deploys

Four workflows, all on a single self-hosted runner. Because one runner
serializes every job, each workflow sets a timeout and cancels superseded runs of
the same ref.

| Workflow | Trigger | Does |
| --- | --- | --- |
| `ci.yml` | Push to `main`, pull request, manual | build, typecheck, lint, format check, test, playground |
| `deploy-docs.yml` | Push of a `@michi-vz/core@*` tag (only when 3 or fewer tags are pushed at once; see Release-Process), manual | Netlify deploy, behind a manual approval |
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

## Dependency alerts (Dependabot) from the command line

Dependabot files alerts against `pnpm-lock.yaml`. You do not have to read them on
the website:

```bash
pnpm audit                 # same advisories, local, no auth; the root script `pnpm run audit` fails below "moderate"
gh api 'repos/beany-vu/michi-vz-mono/dependabot/alerts?state=open&per_page=100' \
  --jq '.[] | "\(.security_advisory.severity)\t\(.dependency.package.name)\t\(.security_vulnerability.vulnerable_version_range)\t\(.security_advisory.summary)"'
```

The `gh` call needs a token with the `security_events` scope (`gh auth refresh -s
security_events`). Without `gh`: `curl -H "Authorization: Bearer $GITHUB_TOKEN"
https://api.github.com/repos/beany-vu/michi-vz-mono/dependabot/alerts?state=open`.

Fix policy: the alerts so far have all been dev-toolchain transitives (vite,
esbuild, vitest, postcss, eslint, storybook chains); the published packages only
depend on d3, dompurify and lit. Fix with scoped `pnpm.overrides` in the root
`package.json` (`"js-yaml@3": "^3.15.1"` style selectors keep majors apart), run
`pnpm install`, then the full gate: `pnpm typecheck && pnpm build && pnpm test`,
`pnpm --filter docs test`, `pnpm verify:playground`, and the storybook build.
No changeset or release is needed unless a published package's own
`dependencies` changed. 2026-09-08: 22 advisories closed this way, including
vitepress 1.6 running on vite 7 through the override.

