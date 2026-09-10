# Adding a chart

A new chart touches roughly 18 places across 6 packages plus the docs app. Work
top down, core first, and keep each package green as you go. Read
[Hard Rules](Hard-Rules) before starting.

Naming, decided once up front: engine `mountXxxChart`, props `XxxChartProps`,
context `XxxChartContext`, element `michi-vz-xxx-chart`, examples key
`xxx-chart`, docs slug `xxx`.

## 1. Core

1. `src/types.ts`: data item, props, series context, chart context. Add the
   context to the `ChartContext` union. Line is the usual template.
2. `src/xxx/`: `data.ts`, `colors.ts`, `geometry.ts`, `renderModel.ts`,
   `renderSvg.ts`, `renderCanvas.ts`, `renderWebgpu.ts`. Or compose existing pure
   layers, see `engine/fanChart.ts`. Canvas is not optional.
3. `src/context/buildXxxContext.ts`, derived from the data model. Include
   `summary` and `a11yTable`. Audit stats naming against existing builders before
   the first publish, since it is permanent public API.
4. `src/engine/xxxChart.ts`: `mountXxxChart`, the 5 plugin hooks wired exactly as
   in `lineChart.ts`, canvas hit-testing, and
   `attachDevtools(instance, host, "xxx-chart", () => baseProps)`.
5. `src/validate/xxxWarnings.ts`, surfaced through `onDataWarning`.
6. `src/index.ts`: export the mount, the context builder, reusable helpers, and
   the new types.
7. Tests: mount in jsdom, assert marks carry `data-label-safe`, assert the
   `getContext()` shape and the a11y summary. Add `xxxReveal.test.ts` and
   `xxxTimeline.test.ts` for the two animation props.

## 2. Web component

8. `src/xxx-chart.ts`, mirroring `line-chart.ts`, light DOM, `plugins` reactive
   property, `getContext()`, `getTools()`, `replay()`.
9. `src/index.ts`: both the side-effect import and the element type export.
10. `tsup.config.ts`: add the entry. The array is explicit, not globbed.
11. `package.json`: add the `./xxx-chart` export key.

## 3. Framework wrappers

Since v1.12.0 every wrapper is split one module per chart, mirroring `wc`, so each
wrapper now costs three edits rather than one. `subpath-parity.test.mjs` fails until
all four packages carry all three.

12. React `src/xxx-chart.tsx`: a `forwardRef` component plus its handle type. Import
    the provider and hook from `./internal/context`; never call `createContext`.
13. Vue `src/xxx-chart.ts` (PascalCase component), Svelte `src/xxx-chart.ts`
    (camelCase action), Angular `src/xxx-chart.ts` (`applyXxxChartProps`, plus
    `import "@michi-vz/wc/xxx-chart"` for the registration side effect).
14. In EACH of the four packages: re-export from `src/index.ts` (the back-compat
    barrel), add the `src/xxx-chart.*` entry to `tsup.config.ts`, and add the
    `./xxx-chart` key to `package.json` exports.

Do NOT add `sideEffects: false` to `packages/angular`; registration is its side effect.
`react`, `vue` and `svelte` keep theirs.

The four wrappers are independent. Do them in parallel.

## 4. Examples

15. `packages/examples/src/index.ts`: a realistic dataset under `"xxx-chart"`.
    Map datasets need density, roughly 30 to 50 points across every continent, or
    the map reads as a scatter plot.

## 5. Docs, 4 locales

16. `charts/<slug>.md` and `api/<slug>.md`, under root, `fr/`, `nl/`, `vi/`.
17. `charts/index.md`: add a bullet and bump the count.
18. `.vitepress/i18n.ts`: `chartNames` in all four locales.
19. `.vitepress/config.ts`: add the slug to `chartOrder`. Missing it hides the
    chart from the nav and sidebar entirely.
20. `.vitepress/theme/previews.ts`: a thumbnail. A missing entry fails silently
    and renders an empty home card, so check the home atlas visually.
21. `.vitepress/theme/ChartAtlas.vue`: a card in the hardcoded `CARDS` array, then
    renumber the roman numerals.
22. `scripts/extract-props.mjs`: add the chart to `CHARTS`. The docs test
    hardcodes the chart count, so bump it.

`llms.txt` and `llms-full.txt` regenerate on every docs build. Commit them, do
not hand-edit. Keep prop JSDoc first sentences readable, since only the first
sentence ships in the llms reference.

## 6. Storybook and playground

23. `apps/storybook/src/<slug>.stories.ts` plus a line in `gallery.stories.ts`.
24. `playground/index.html`: a self-test card. Not optional. It is the only gate
    that catches SVG cascade and canvas colour-probe bugs, which jsdom cannot see.

## 7. Insights

Judge whether the chart fits. Narrate, agent, MCP, SQL, and embeddings are
generic over `ChartContext` and work for free once `summary` and `stats` are
good. Add a `narrate.test.ts` case. Forecast and anomaly adapters only apply to
charts with a temporal axis.

## 8. Bump the count

```bash
grep -rniE "[0-9]+ charts?|twenty-(one|two)" --include="*.md" --include="*.vue" .
```

Hits live in the root README, every package README, `apps/docs/index.md`,
`apps/docs/charts/index.md`, `.vitepress/theme/Layout.vue`, and
`apps/docs/scripts/extract-props.test.mjs`, which is a real test and fails CI.

## Adding a prop to an existing chart

Smaller, but the same drift traps apply. In order: failing test, `types.ts`
JSDoc, engine and renderers, context if it should be observable, then:

- **Web component**: three edits in `packages/wc/src/<chart>.ts`: a
  `static properties` entry (primitive -> `{type, attribute: "kebab-case"}`,
  object/array/function -> `{attribute: false}`), a typed field, and a
  `chartProps` getter line.
- **Angular**: one `if (props.x !== undefined) el.x = props.x;` line in
  `apply<Chart>Props`. React, Vue and Svelte pass props through.
- `pnpm --filter docs test`: the wrapper-parity guard fails if either forward is
  missing. `tsc` cannot catch it, since omitting an optional prop is not a type
  error.
- Docs: a section in `charts/<slug>.md` in all four locales (`api/<slug>.md`
  regenerates from `props.json`), an example, a playground self-test.
- Changeset, what's-new in four locales, this wiki's
  [Chart Catalogue](Chart-Catalogue) row if the capability is user-visible.

## 9. Verify

```bash
pnpm --filter @michi-vz/core typecheck && pnpm --filter @michi-vz/core test
pnpm --filter @michi-vz/wc typecheck
pnpm -r --filter "./packages/{react,vue,svelte,angular}" typecheck
pnpm --filter @michi-vz/examples typecheck
pnpm --filter @michi-vz/storybook typecheck
pnpm --filter "docs..." build
pnpm --filter docs test
pnpm verify:playground
```

Then screenshot the chart on light and dark. If the chart has a bespoke visual
shape, screenshot every iteration rather than sculpting path maths from text.

Add a changeset crediting every affected package, including Vue and Svelte. Their
code may come free through pass-through, but their release notes do not.
