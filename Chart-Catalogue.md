# Chart catalogue

22 charts. Every one runs from the core engine, the web component, and all four
framework wrappers, in SVG and canvas. Scatter also has an experimental WebGPU
path; the other charts accept `renderer: "webgpu"` and fall back to canvas.

Each name links to its live demo page on the docs site.

## Trends

| Chart | For |
| --- | --- |
| [Line](https://michi-vz.netlify.app/charts/line) | Trends over time, one or many series, optional gap detection. Since core 1.30.0, `areaFill` fades each series' colour down to a baseline under its line and `lastPointLabel` prints the latest value above the last point (svg text in every renderer, kept in exports) |
| [Fan](https://michi-vz.netlify.app/charts/fan) | Forecast fan: history, dashed median, nested confidence bands |
| [Range](https://michi-vz.netlify.app/charts/range) | Min and max bands per series over time |

## Composition

| Chart | For |
| --- | --- |
| [Area](https://michi-vz.netlify.app/charts/area) | Part-to-whole over time, stacked; `stacked: false` overlaps series that don't add up (shares, rates) |
| [Ribbon](https://michi-vz.netlify.app/charts/ribbon) | Stacked columns linked by connector ribbons across periods |
| [Vertical Stack Bar](https://michi-vz.netlify.app/charts/vertical-stack-bar) | Stacked columns with an explicit missing-data marker |
| [Bar-Bell](https://michi-vz.netlify.app/charts/bar-bell) | Cumulative horizontal segments with end-cap circles |
| [Treemap](https://michi-vz.netlify.app/charts/treemap) | Hierarchical tiles, optional two-part split, mobile stack layout. Since core 1.31.0, `tileRadius` rounds every tile the same in svg, canvas and webgpu |
| [Pie / Donut](https://michi-vz.netlify.app/charts/pie) | Share of a whole, `innerRadiusRatio` for a donut |
| [Bubble](https://michi-vz.netlify.app/charts/bubble) | Gravity-clustered circles, optional realized core and untapped ring |

## Comparison

| Chart | For |
| --- | --- |
| [Comparable Bar](https://michi-vz.netlify.app/charts/comparable) | Two overlaid horizontal sub-bars per label, based against compared. Since core 1.26.0, `barRadius` sets the corner radius in px (default 5; `0` = square), clamped to half the bar's width or height identically in svg and canvas; webgpu stays square |
| [Comparable Vertical Bar](https://michi-vz.netlify.app/charts/comparable-vertical-bar) | The same pairing as columns, with a change arrow per pair. Since core 1.26.0, `barRadius` sets the corner radius (default 5; `0` = square), same clamp as the horizontal chart |
| [Dual Bar (Tornado)](https://michi-vz.netlify.app/charts/dual) | Diverging bars from a centre line, population pyramids |
| [Gap](https://michi-vz.netlify.app/charts/gap) | Two values per label joined by a gap bar |
| [Radar](https://michi-vz.netlify.app/charts/radar) | Several entities across shared axes, one polygon each. Since core 1.22.0 the hovered POLE is resolved in every renderer, so `tooltipFormatter` receives `date` (the axis label) on svg too, and dimmed series are not hit-tested. `niceMaxValue` (core 1.28.0) rounds the outer ring to a round number |
| [Gauge (Rings)](https://michi-vz.netlify.app/charts/gauge) | Concentric rings, one per item, with a centre readout. Since core 1.23.0, `sweepAngle` draws a PARTIAL gauge (track AND arc span it, so `startAngle: -90, sweepAngle: 180` is the classic half gauge) and `gradient` strokes the arc with a linear multi-stop ramp anchored to the full sweep; since core 1.24.0, `min`, `ticks`, `endLabels`, `valueMarker` and `sweepFit` position a value within a range (svg annotations in every renderer, an overlay above canvas/WebGPU, carried into svg and PNG exports); since core 1.25.0, `annotationTooltipFormatter` gives each marker, tick and end label its OWN hover readout, resolved from geometry at the host level (the annotations stay pointer-events:none) so it works in every renderer and leaves the active ring — and the centre readout — untouched |
| [Fountain (Jet d'Eau)](https://michi-vz.netlify.app/charts/fountain) | A stem up to the usual value (big dot), a bell from the lowest to the highest value, and one small dot per real measurement; reference lines count how often a line was crossed ("17 of 20 within 45 min"). Experimental |

## Correlation and flow

| Chart | For |
| --- | --- |
| [Scatter](https://michi-vz.netlify.app/charts/scatter) | Two numeric variables, bubble size for a third |
| [Sankey](https://michi-vz.netlify.app/charts/sankey) | Flows between nodes, band thickness is the value; `hoverHighlight` brings a hovered node's or flow's links forward |
| [Radial Tree](https://michi-vz.netlify.app/charts/radial-tree) | Radial dendrogram with adaptive label density |

## Maps

| Chart | For |
| --- | --- |
| [Choropleth Map](https://michi-vz.netlify.app/charts/choropleth-map) | Your GeoJSON shaded by threshold scale or category map, 13 projections; `sequentialScheme(name, count)` (core 1.28.0) gives ColorBrewer palettes for `colorScale.range` without d3 |
| [Symbol Map](https://michi-vz.netlify.app/charts/symbol-map) | Lng/lat symbols: force de-overlap, exact placement, or equal hexagon tiles on a honeycomb (`shape: "hexagon"`, `positionMode: "honeycomb"`) with a value colour scale and pin markers; `honeycomb.placement: "geographic"` keeps neighbouring tiles in their real order, `honeycomb.reserve: "all"` keeps the layout fixed when values change, a marker `tile` pins a tile wherever it lands, and `fit: "width"` keeps the layout on any screen (laid out once, scaled to the container) |

Map data is never bundled. `geography` is always a prop.
