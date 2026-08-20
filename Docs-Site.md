# Docs site

VitePress, in `apps/docs`, deployed to Netlify at
[michi-vz.netlify.app](https://michi-vz.netlify.app/).

```bash
pnpm --filter "docs..." build   # the trailing dots build workspace deps first
```

Run the site itself through Docker rather than starting it directly.

## Layout

| Path | Content |
| --- | --- |
| `charts/<slug>.md` | Live demo plus per-framework code group |
| `api/<slug>.md` | Props table, events, `getContext()` |
| `guide/` | Getting started, installation, provider, LLM context, insights, devtools, what's new, why |
| `fr/` `nl/` `vi/` | Full mirrors of the English tree |
| `.vitepress/i18n.ts` | Nav, sidebar, footer, chart display names, all locales |
| `.vitepress/config.ts` | `chartOrder`, which drives sidebar and nav |
| `.vitepress/theme/previews.ts` | Home atlas thumbnails |
| `.vitepress/theme/ChartAtlas.vue` | Home atlas cards, a separate hardcoded list |
| `public/llms.txt` `llms-full.txt` | Generated on every build, commit but never hand-edit |

English is the source. Each locale mirrors it. Translate prose only: code blocks,
component tags, and frontmatter keys stay as they are, and internal links keep
their locale prefix, for example `/fr/guide/why`.

## Keep this wiki in sync

Any change to the VitePress docs that changes facts on this wiki, a new chart, a
renamed prop, a new package, a changed workflow, updates the matching wiki page in
the same pass. The docs site stays the detailed reference; the wiki stays the
short version plus the contributor handbook.

## Copy rules

- No em-dashes or en-dashes anywhere, in any locale.
- Never mention or compare other charting libraries, including name-free phrasing
  like "no other library".
- No "we", "our", or "us". This is a solo project. Use passive or impersonal
  phrasing.
- Vietnamese copy reads as native Vietnamese, with developer terms left in
  English.
- Every page leads with a hook and a live demo, then the reference detail.
- Any demo whose colours are not named on the canvas shows a legend.
