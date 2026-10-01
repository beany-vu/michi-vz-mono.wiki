# Release process

Changesets drives versioning and publishing. Publishing is deliberate and manual.

## 1. Add a changeset with the change

```bash
pnpm changeset
```

Credit every affected package, including the wrappers that get the change for
free through pass-through. Their code may be free, their release notes are not.

## 2. Version, then COMMIT the bump

```bash
pnpm version-packages
```

Then write the what's-new entry (all four locales, see below) and **commit the
bump before anything is published**. `changeset publish` tags whatever `HEAD`
is: an uncommitted bump strands the release tags on a commit that does not
contain the release, and the GitHub Releases come out empty (it has happened
twice). The Release workflow's `changesets/action` also does this step in CI
when changesets are pending; with no pending changesets it publishes directly.

## 3. Publish

```bash
pnpm release              # turbo build, then changeset publish
git push origin --tags    # see the note below: this does NOT create the Releases
```

**Two things to expect here, both observed repeatedly:**

1. **The first `pnpm release` publishes only some packages.** `core` and `devtools`
   failed on the first run of three consecutive releases (both 2026-09-08 releases and
   2026-09-10). Treat a second `pnpm release` as a normal part of the procedure, not a
   recovery step: changesets skips already-published versions and completes the
   stragglers. Until it does, every framework wrapper is uninstallable, because each
   pins `core` EXACTLY (`@michi-vz/react@1.12.0` requires `@michi-vz/core@1.22.0`, and
   a missing core makes `npm install @michi-vz/react` fail outright). Always verify
   with a direct registry read before telling anyone the release is out.
2. **Pushing tags does NOT create the GitHub Releases, and does NOT deploy the docs.**
   Cause found 2026-10-01: GitHub creates no push event at all when MORE THAN THREE
   tags are pushed at once, and every release pushes eight. So neither
   `github-releases.yml` nor `deploy-docs.yml` (trigger `@michi-vz/core@*`) ever fires
   from `git push origin --tags`. Start the docs deploy by hand with
   `gh workflow run deploy-docs.yml --ref main`, or push the core tag on its own first
   (`git push origin @michi-vz/core@<v>`) and the rest afterwards. The Releases appear at the
   next daily cron (~11:16 UTC), or immediately if you run the workflow manually from
   the Actions tab. It is idempotent, so a manual run is always safe.

Publishing goes through the granular npm token in `~/.npmrc` (local) or the
repo secret `NPM_TOKEN` (Actions). Granular tokens expire every 90 days; refresh
both places together.

## 4. Verify every package before touching a consumer

`changeset publish` continues past a failed package. In both releases on
2026-09-08 the first run published six of eight and left `core` and `devtools`
out; because the wrappers pin their siblings exactly (`angular` -> `core`,
`react` -> `devtools`), `latest` was uninstallable until a second `pnpm release`
completed the set. Changesets skips already-published versions, so the re-run
is safe.

Check the packument, not `npm view` (it lagged the registry by minutes):

```bash
for p in core wc angular react vue svelte devtools insights; do
  curl -s "https://registry.npmjs.org/@michi-vz%2F$p" | grep -o '"latest":"[^"]*"'
done
```

Only then: approve the `docs-production` deploy gate, and bump the consumers
(thd, investment-dashboard, sdg-trade). A docs deploy before npm has the version
advertises a version that 404s.

In CI this is the Release workflow: Actions tab, "Run workflow". It is
`workflow_dispatch` only, so it never runs on push and adding `NPM_TOKEN` never
triggers an auto-publish. Requires the repo secret `NPM_TOKEN`, a granular token
with publish rights to the `@michi-vz` scope.

## Also update on a release

- `apps/docs/guide/whats-new.md` and `fr/`, `nl/`, `vi/`: a `## v<react version>`
  heading, the "Package versions:" line, one bullet per change linking the chart
  page (take link text from each locale's chart page `title`).
- The regenerated `apps/docs/public/llms*.txt` (the release build rewrites the
  version stamps): commit them right after publishing.
- **This wiki**: [Packages](Packages) versions on every release; the
  [Chart Catalogue](Chart-Catalogue) row when a chart gains a capability;
  [Troubleshooting](Troubleshooting) and this page when a trap was learned. The
  wiki is its own repository (`git clone
  https://github.com/beany-vu/michi-vz-mono.wiki.git`), so it needs its own
  commit and push.

## Rules

- Publishing is an owner action. Never run `pnpm release`, `changeset publish`,
  or `deploy:docs` on someone else's behalf.
- Do not commit mid-flight. Keep the tree green and commit near the end of a
  phase. The one exception is the version bump, which must be committed BEFORE
  publishing.
- Nothing gets committed or pushed until the change has actually been tested.
