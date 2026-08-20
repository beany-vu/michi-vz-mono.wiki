# Hard rules

Each of these breaks charts silently, with no build error and no failing unit
test. They were learned the expensive way in the predecessor library.

## 1. Light DOM only, never shadow DOM

The canvas renderer resolves mark colours by running `getComputedStyle` on probe
elements placed in the page, so consumer CSS reaches canvas pixels. Shadow DOM
cuts that off. Every Lit element therefore does:

```ts
createRenderRoot() { return this; }
```

Colour resolution lives in `packages/core/src/canvas/resolveMarkColors.ts`.

## 2. `sanitizeForClassName` is the only allowed transform

`packages/core/src/math/sanitize.ts`, `/[^a-z0-9]/gi` to `_`. Every renderer and
every per-label CSS rule must use it. A slightly different transform makes canvas
marks invisible rather than throwing.

## 3. Every mark carries `data-label` and `data-label-safe`

That pairing is what lets consumer CSS and the colour probe agree:

```css
.line[data-label-safe="North"] { stroke: #a3271f; }
```

Canvas colour probes must satisfy both the descendant and the same-element CSS
form.

## 4. `core.css` never sets `fill` or `stroke`

Colours are the consumer's contract. The stylesheet does layout, tooltips, and
transitions only, namespaced under `.michi-vz`.

## 5. `ChartContext` comes from the data model, not the DOM

This is what makes SVG and canvas contexts identical. A test asserts it.

## 6. VerticalStackBar keeps its marker guard

`Object.prototype.hasOwnProperty.call` for the missing-data marker, plus its
tests. Sparse datasets depend on it.

## 7. Chrome quad and data-state gating

Every chart wires `isLoading`, `isNodata`, `noDataLabel`, and
`suppressDefaultOverlay` through `applyChartChrome`, and the engine gates mark
drawing on the data state including canvas teardown. An overlay drawn over still
painted marks is a bug. `lineChart.ts` is the reference implementation.

## 8. Charts must read on light and dark

Text uses `var(--michi-vz-ink, currentColor)`, never a hardcoded dark hex. Any
tint effect is a solid colour plus a white veil, not `opacity` over the
background, which goes muddy on dark. Screenshot both before calling a chart
done.

## 9. Sizing from a padded host

`clientWidth` includes padding. Subtract `paddingLeft` and `paddingRight` or the
chart overflows its host.
