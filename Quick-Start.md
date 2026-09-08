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

`@michi-vz/angular` is a thin layer over the web components: it registers the
elements and gives you typed `apply<Chart>Props` functions plus `bindChart`,
which re-applies a `Signal<Props>` whenever it changes. Angular 16 and up.

```ts
import {
  afterNextRender, Component, CUSTOM_ELEMENTS_SCHEMA, ElementRef, inject, Injector,
  input, viewChild,
} from "@angular/core";
import { applyLineChartProps, bindChart, type LineChartElement, type LineChartProps } from "@michi-vz/angular";

@Component({
  selector: "app-trend",
  standalone: true,
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  template: `<michi-vz-line-chart #chart></michi-vz-line-chart>`,
})
export class TrendComponent {
  readonly props = input.required<LineChartProps>();
  private readonly chart = viewChild.required<ElementRef<LineChartElement>>("chart");
  private readonly injector = inject(Injector);

  constructor() {
    afterNextRender(() => {
      const el = this.chart().nativeElement;
      // Events carry a colon, which Angular templates parse as a target prefix
      // (window:, document:) - listen imperatively instead of (michi-vz:x)="...".
      el.addEventListener("michi-vz:dataprocessed", (e) => console.log((e as CustomEvent).detail));
      // afterNextRender runs outside the injection context: pass the injector.
      bindChart(el, this.props, applyLineChartProps, this.injector);
    });
  }
}
```

Size the element yourself (a `ResizeObserver` on the host feeding `width` into
the props signal works well); the engine draws at the `width`/`height` it is
given. Consumer CSS reaches the marks on the svg renderer, so keep
`renderer: "svg"` when you override stroke widths or marker radii.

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
