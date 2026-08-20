# Quick start

Install one package for your stack. The framework wrappers pull in
`@michi-vz/core` automatically.

```bash
npm i @michi-vz/react     # or /vue, /svelte, /angular, /wc, /core
```

Import the stylesheet once, anywhere in the app:

```ts
import "@michi-vz/core/styles.css";
```

It does layout, tooltips, and transitions only. Colours stay yours, see
[Hard Rules](Hard-Rules).

## React

```tsx
import { LineChart } from "@michi-vz/react";

<LineChart dataSet={data} xAxisDataType="date_annual" detectGaps renderer="svg" />;
```

## Vue

```vue
<script setup lang="ts">
import { LineChart } from "@michi-vz/vue";
</script>

<template>
  <LineChart :dataSet="data" xAxisDataType="date_annual" />
</template>
```

Object and array props are element properties, never attributes. A prop typed
`false | X[]` arrives as `false` when omitted, so default it to `undefined`.

## Svelte

Wrappers are actions, one per chart:

```svelte
<script lang="ts">
  import { lineChart } from "@michi-vz/svelte";
</script>

<div use:lineChart={{ dataSet: data, xAxisDataType: "date_annual" }}></div>
```

## Angular

```ts
import { applyLineChartProps } from "@michi-vz/angular";
// then apply to a <michi-vz-line-chart> element reference
```

## Web component, no build step

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@michi-vz/wc/dist/michi-vz-wc.bundle.js"></script>
<michi-vz-line-chart id="c" width="600" height="300" chart-title="Sales"></michi-vz-line-chart>
<script>
  const c = document.getElementById("c");
  c.dataSet = [{ label: "North", series: [{ date: 2016, value: 10, certainty: true }] }];
  c.addEventListener("michi-vz:highlight", (e) => console.log(e.detail));
  const ctx = c.getContext();
</script>
```

## Imperative engine, no framework

```ts
import { mountLineChart } from "@michi-vz/core";

const chart = mountLineChart(el, { dataSet, width: 600, height: 300 });
chart.update(nextProps);
chart.getContext();
chart.destroy();
```

Only an engine mount gives you `update()`, `getContext()`, and `destroy()`
directly. The web component exposes the full prop surface and its own
`getContext()`.

## Full docs

Per-chart props, events, and live demos: https://michi-vz.netlify.app/
