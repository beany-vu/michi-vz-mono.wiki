# Packages

All published under the [@michi-vz](https://www.npmjs.com/org/michi-vz) npm
scope. Versions below are the state of `main` on 2026-09-08 (release v1.11.12); npm is
the source of truth.

| Package | Version | For |
| --- | --- | --- |
| `@michi-vz/core` | 1.21.0 | The engine. No framework dependencies |
| `@michi-vz/wc` | 1.14.0 | Native web components, Lit, light DOM |
| `@michi-vz/react` | 1.11.12 | React 18 and up |
| `@michi-vz/vue` | 1.7.12 | Vue 3 |
| `@michi-vz/svelte` | 1.7.12 | Svelte 4 and up |
| `@michi-vz/angular` | 1.14.0 | Angular 16 and up |
| `@michi-vz/insights` | 0.2.27 | Opt-in AI layer. Experimental |
| `@michi-vz/devtools` | 0.2.27 | In-page inspect, diff, profile, audit. Dev dependency |
| `@michi-vz/examples` | 1.1.12 | Shared example datasets, used by docs and Storybook |

Versions differ per package because Changesets only bumps what a change
actually touches.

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
