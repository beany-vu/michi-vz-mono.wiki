# Packages

All published under the [@michi-vz](https://www.npmjs.com/org/michi-vz) npm
scope. Versions below are the state of `main` on 2026-09-21 (release v1.12.3); npm is
the source of truth.

| Package | Version | For |
| --- | --- | --- |
| `@michi-vz/core` | 1.25.0 | The engine. No framework dependencies |
| `@michi-vz/wc` | 1.15.0 | Native web components, Lit, light DOM |
| `@michi-vz/react` | 1.12.3 | React 18 and up |
| `@michi-vz/vue` | 1.8.3 | Vue 3 |
| `@michi-vz/svelte` | 1.8.3 | Svelte 4 and up |
| `@michi-vz/angular` | 1.15.3 | Angular 16 and up |
| `@michi-vz/insights` | 0.2.31 | Opt-in AI layer. Experimental |
| `@michi-vz/devtools` | 0.2.31 | In-page inspect, diff, profile, audit. Dev dependency |
| `@michi-vz/examples` | 1.1.16 | Shared example datasets, used by docs and Storybook |

Versions differ per package because Changesets only bumps what a change
actually touches.

## Importing a single chart

Since v1.12.0 every framework package exposes one subpath per chart, matching
`wc`, so a bundler can drop the charts you do not use:

```ts
import { RadarChart } from "@michi-vz/react/radar-chart";
import { RadarChart } from "@michi-vz/vue/radar-chart";
import { radarChart } from "@michi-vz/svelte/radar-chart";
import { bindChart, applyRadarChartProps } from "@michi-vz/angular/radar-chart";
```

The bare barrel still works and still registers every element, so this is purely
additive. `apps/docs/scripts/subpath-parity.test.mjs` fails if a chart is missing
a subpath in any of the five packages.

## What insights covers

`forecast`, `anomaly`, `narrate`, `sql`, `embeddings`, `agent`, `mcp`,
`sonify`, `validate`. It runs client side, is always lazily imported, and core
carries zero AI dependencies. No ML model is ever bundled.

Anything generic over `ChartContext` (narrate, agent, MCP, SQL, embeddings)
works for a new chart for free. Time-series plugins (forecast, anomaly) need a
temporal axis and an adapter.

## Dependency policy

Permissive OSS only: MIT, Apache, BSD, ISC. tsup externalizes dependencies and
peer dependencies automatically. The `wc` browser bundle is the exception and
inlines everything.
