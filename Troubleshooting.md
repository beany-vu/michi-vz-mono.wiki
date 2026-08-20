# Troubleshooting

Failure modes that give no error message. Check [Hard Rules](Hard-Rules) first.

## Canvas marks are invisible, SVG is fine

Colour resolution failed. Either the element is in shadow DOM, or a label was
sanitized with something other than `sanitizeForClassName`, or the consumer CSS
form does not match what the probe queries. Probes must satisfy both the
descendant and the same-element form.

## Hover works in SVG but not canvas

Canvas marks have no DOM, so `onEnter` and `onLeave` never fire. The engine has to
own hit-testing. If hover is off by a fixed distance, the pointer is being compared
to plot-local marks without subtracting `margin.left` and `margin.top`. Test with a
non-default margin, since jsdom's zero `getBoundingClientRect` hides this whole bug
class.

## A "no data" overlay appears over painted marks

Mark drawing is not gated on the data state, and canvas is not being torn down.
Mirror `lineChart.ts`.

## A new chart never shows on the docs home page

`previews.ts` fails silently. A missing thumbnail entry renders an empty card
with no build error and no failing test. Also check the `CARDS` array in
`ChartAtlas.vue`, which is a separate list.

## A new chart is missing from the docs nav and sidebar

Its slug is not in `chartOrder` in `.vitepress/config.ts`. The pages still exist
and are still reachable by URL, so nothing fails.

## The chart overflows its container

`clientWidth` includes padding. Subtract `paddingLeft` and `paddingRight`.

## Text is unreadable on a dark background

A hardcoded dark hex somewhere. Use `var(--michi-vz-ink, currentColor)`. Muddy
tints mean `opacity` over the background instead of a solid colour plus a white
veil.

## A Vue prop typed `false | X[]` arrives as `false`

Vue's Boolean cast for an absent prop. Fix with
`withDefaults(..., { prop: undefined })`.

## `pnpm` is missing, or a Docker run leaves root-owned files

Docker containers can leave a root-owned `.pnpm-store` and a root-owned docs
`dist` behind, which makes a later host-side docs build fail. Build through
Docker in that case, or clear the root-owned paths.

## `verify:playground` fails in CI but passes locally

Usually missing Chromium system libraries on the runner host, not a chart bug.
See [CI and Deploys](CI-and-Deploys).
