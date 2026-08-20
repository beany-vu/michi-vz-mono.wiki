# Architecture

```
@michi-vz/core  (plain TS engine, d3 only)
      |
      +-- @michi-vz/wc        (Lit elements, light DOM)
      |         |
      |         +-- @michi-vz/angular   (element bindings)
      |
      +-- @michi-vz/react  /  vue  /  svelte   (thin wrappers over the engine)
      |
      +-- @michi-vz/insights  (lazy, opt-in AI)
      +-- @michi-vz/devtools  (opt-in panel)
```

## Per chart, inside core

| Path | Role |
| --- | --- |
| `src/types.ts` | `XxxChartProps`, data item types, `XxxChartContext`, added to the `ChartContext` union |
| `src/xxx/data.ts` | Raw props to a processed model plus domains |
| `src/xxx/colors.ts` | Label to colour resolution |
| `src/xxx/geometry.ts` `renderModel.ts` | Pure layout maths, no DOM |
| `src/xxx/renderSvg.ts` `renderCanvas.ts` `renderWebgpu.ts` | Three painters over ONE render model |
| `src/context/buildXxxContext.ts` | `ChartContext` derived from the data model |
| `src/engine/xxxChart.ts` | `mountXxxChart(host, props, opts)`, the orchestrator |
| `src/validate/xxxWarnings.ts` | Data warnings surfaced via `onDataWarning` |

The pure layer never touches the DOM. Only the renderers and the engine do.

## What a mount returns

```ts
{ update, getContext, use, getTools, destroy }
```

Wrapped in `attachDevtools(instance, host, "xxx-chart", () => baseProps)` so the
devtools panel can see it. That call is a no-op until devtools is enabled.

## Renderers

`renderer: "svg" | "canvas" | "webgpu"`. Canvas is not optional and is built
alongside SVG for every chart. WebGPU is real on Scatter and delegated elsewhere,
downgrading to canvas when unavailable. `ChartContext.renderer` reports the
renderer that actually painted.

Axes, titles, and tooltips stay on the SVG layer in every mode. Canvas marks have
no DOM, so the engine owns hit-testing: build `hitData` in pixel space, handle
`mousemove`, then call `showTooltip` and `onHighlightItem`. Subtract
`margin.left` and `margin.top` before comparing the pointer to plot-local marks.

## ChartContext

Derived from the data model, never from the DOM, so SVG and canvas produce an
identical context. A test enforces this; keep it passing. It carries structured
data, stats, a rule-based natural-language summary, and a hidden accessibility
table mirror. Stats field names are permanent public API: extremum fields are
`min` and `max`.

Charts with a temporal axis that can carry forecasts expose provenance through
`provenanceCounts()` in `src/math/provenance.ts`. Prefer `predicted` over
`certainty`, which `detectGaps` already overloads.

## Animations

Two opt-in props on every chart. `progressiveDraw` is a reveal wipe that clips
the marks group only. `timeline` plays through periods, using
`createEngineTimeline` for snapshot charts and `createCumulativeTimeline` for
time-axis charts. `timeline` wins over `progressiveDraw`, WebGPU stays inert, and
both respect `prefers-reduced-motion`.

## Build

pnpm workspaces, Turborepo, Changesets, tsup. Output is ESM plus CJS plus types,
`sideEffects: false`, with per-chart sub-path exports for tree-shaking.
