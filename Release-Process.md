# Release process

Changesets drives versioning and publishing. Publishing is deliberate and manual.

## 1. Add a changeset with the change

```bash
pnpm changeset
```

Credit every affected package, including the wrappers that get the change for
free through pass-through. Their code may be free, their release notes are not.

## 2. Version

The Release workflow runs `changesets/action`, which opens or updates a
"Version Packages" pull request whenever changesets are pending. Merging that
pull request writes the new versions and changelogs.

Locally the same step is `pnpm version-packages`.

## 3. Publish

```bash
pnpm release   # turbo build, then changeset publish
```

In CI this is the Release workflow: Actions tab, "Run workflow". It is
`workflow_dispatch` only, so it never runs on push and adding `NPM_TOKEN` never
triggers an auto-publish. Requires the repo secret `NPM_TOKEN`, a granular token
with publish rights to the `@michi-vz` scope.

## Also update on a release

- `apps/docs/guide/whats-new.md`, in all four locales.
- This wiki, if anything on it changed. See [Docs Site](Docs-Site).

## Rules

- Publishing is an owner action. Never run `pnpm release`, `changeset publish`,
  or `deploy:docs` on someone else's behalf.
- Do not commit mid-flight. Keep the tree green and commit near the end of a
  phase.
- Nothing gets committed or pushed until the change has actually been tested.
