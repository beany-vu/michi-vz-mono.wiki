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

## `sharedTooltip` on a LineChart shows nothing (svg renderer)

Fixed in core 1.20.1. Before that the shared (column) tooltip and host
click-to-pin only ran on the canvas/webgpu renderers; on svg the per-line
overlays showed the single-series tooltip and the formatter was never called.
Symptom: the crosshair moves, the tooltip holds `<strong>Label</strong><br>year:
value` and stays hidden. Upgrade; no consumer change needed.

## After upgrading to core 1.29, `timeline().seek(n)` lands on a different step

Since core 1.29 `seek` looks for the period first, comparing as text, and treats a number as a
position (0 = first) only when no period matches. So `seek(2021)` finds the period 2021 whether
the dates are numbers or strings, but code that passed a position which is also a period value,
such as `seek(2)` on months 1 to 12 or on periods `[1, 2, 3, 4]`, now lands on the period 2, not
the third step. Call `seekIndex(i)` to go by position; the built-in scrubber does.

## An Angular chart element renders nothing, and nothing throws

You marked `packages/angular` (or one of its per-chart modules) `sideEffects: false`.

Registering the custom element IS the side effect: each `packages/angular/src/<chart>.ts`
begins `import "@michi-vz/wc/<chart>"` purely for that registration. Declaring the module
pure invites the bundler to drop that import, so `<michi-vz-radar-chart>` stays an
unupgraded unknown element: it lays out as an empty inline box, and no error is raised.

`packages/angular` must have NO `sideEffects` key at all. `react`, `vue` and `svelte`
keep `"sideEffects": false`, correctly, because they call `mount*` directly and register
nothing. The asymmetry looks like an oversight and is not; `subpath-parity.test.mjs`
asserts both halves so it cannot be "tidied up".

## MichiVzProvider is mounted but colours fall back to defaults (React)

Two `createContext` calls exist. React context identity is per module instance, so a
provider created in one module cannot be read by a hook created in another: the consumer
silently receives the default state, and `colorsMapping` / `disabledItems` appear to be
ignored. Nothing throws.

Every chart module must import the provider and hook from `packages/react/src/internal/context.tsx`,
the single module that owns the context, and must never call `createContext` itself.
Two guards cover this: a runtime test that renders a subpath-imported chart under a
barrel-imported provider, and a build check that exactly one emitted chunk contains
`createContext`.

## `pnpm release` reports success but a package is not actually on npm (E409 "previously staged version")

This is the mechanism behind the long-running "core and devtools fail the first run" pattern,
identified on 2026-09-11 after it recurred on a FOURTH consecutive release.

**It is not limited to core and devtools.** On 2026-09-21 (v1.12.3, the FIFTH consecutive
occurrence) all EIGHT packages staged on the first run, and they cleared in waves over three
runs: core, devtools and insights after ~100s; react and svelte on the third run; wc, angular
and vue ~140s after that. Budget for several runs and poll the registry between them rather
than assuming a package is broken because it is still missing.

**A second run is not always needed.** On 2026-09-25 (v1.12.4, the sixth occurrence) all
eight 404'd on the version path straight after a "success", then landed ON THEIR OWN from
that single run in waves over about four minutes (vue, svelte, devtools and insights first,
wc last). So poll the version paths every 15s or so for a few minutes BEFORE re-running
`pnpm release`; re-run only for a package that is still missing after that.

Symptom sequence:

1. `pnpm release` prints `success packages published successfully` for all eight packages.
2. A direct registry read shows two of them missing. Check the VERSION path, not the
   dist-tag: `curl -s -o /dev/null -w "%{http_code}" https://registry.npmjs.org/@michi-vz%2Fcore/1.23.0`.
   A 404 there, and the version absent from the packument's `versions` list, means it really
   did not publish. (Do not trust `npm view`; it lags.)
3. A second `pnpm release` fails with
   `E409 Conflict - Cannot publish over previously staged version "1.23.0"`.
4. A few minutes later, a third `pnpm release` reports the version is already published, and
   the registry agrees.

So the version is not lost: npm holds it in a **staged** state that neither serves it nor
allows re-publishing, and it completes server-side on its own. **E409 here means "wait", not
"broken".** Do not bump to a new version to escape it, and do not try to force-publish: both
make the mess permanent.

**While it is stuck, every framework wrapper is uninstallable at `latest`**, because each pins
`core` EXACTLY. `npm install @michi-vz/angular` fails with
`ETARGET No matching version found for @michi-vz/core@1.23.0`. That breaks any consumer CI
that installs `@latest`, so verify before announcing a release, and re-run until the registry
confirms.

Note the first run can report success for a package that did not land, so the publish output
is not evidence. Only a registry read is.

### The mirror image: the registry is fine but `npm install` says ETARGET

Once every version path returns 200 AND the packument's `dist-tags.latest` names the new
version, the release IS live. If `npm install --dry-run @michi-vz/angular@latest` still fails
with `ETARGET No matching version found`, that is npm's **locally cached packument**, not the
registry - the same error text as the staged case, from the opposite cause. Re-run with
`--prefer-online` to force revalidation. Check the registry first, so you know which of the
two you are looking at.

## A release published six packages and `latest` is uninstallable

`changeset publish` continues past a failed package, and the wrappers pin their
siblings exactly (`angular` -> `core`, `react` -> `devtools`). Re-run
`pnpm release` (it skips published versions), then verify every packument. See
[Release Process](Release-Process).

## Angular: `(michi-vz:dataprocessed)` in a template does not compile

Angular parses the part before the colon as an event target (`window:`,
`document:`). Listen imperatively: `el.addEventListener("michi-vz:dataprocessed",
handler)` in `afterNextRender`, and pass the `injector` to `bindChart` because
that callback runs outside the injection context.


## `pnpm release` fails with E403 "Two-factor authentication ... is required"

Seen 2026-10-01. `npm login` gives a session that needs a one-time code for every
publish, and `changeset publish` in a non-interactive shell cannot answer the
prompt, so all eight packages are refused and nothing is published or staged. Use
a granular access token with "bypass 2FA" in `~/.npmrc` (the 90-day kind), or run
`pnpm release` yourself in an interactive terminal. An E401 on `npm whoami` before
that means the token itself is dead.

## A tooltip near the right edge is cut off or squeezed into a narrow column

Fixed in core 1.31.2. Every chart now places its tooltip through `render/placeTooltip.ts`,
which measures the tooltip at left 0 (its natural width) before deciding to flip, and flips at
the window edge as well as the host edge. A new chart must call `placeTooltip(host, tooltip, ev)`
AFTER setting the content and visibility, never set `tooltip.style.left/top` itself.

