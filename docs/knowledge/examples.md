# Examples

**Scope** — The example pages under `examples/` and their committed compiled
output.

**Related knowledge** — [Entry point](../../AGENTS.md) ·
[Variants and styling](variants.md) · [Build and packaging](build.md)

**Source** — [`examples/`](../../examples/) ·
[`examples/index.html`](../../examples/index.html)

## Examples invariants

- **There are eight example pages: one per variant plus `autoplay`,
  `fixed-header` and `auto-size`** —
  `examples/{rail,stack,tabs,list,list-alternating,autoplay,fixed-header,auto-size}/`,
  indexed by `examples/index.html`. (Pre-2.0 the set was
  horizontal/vertical/autoplay; those two directories no longer exist. A
  dedicated `element` page existed for one release and was deleted: with the
  element being the only integration, ALL pages demonstrate it.)
  Every page's root is `<timelinr-slider>` configured purely by
  `data-timelinr-*` attributes; every `main.ts` is just
  `import '../../src/element'` (the self-registering side effect) plus, where
  a demo needs it, code against the element's public surface (`autoplay`'s
  theme switcher writes `data-timelinr-theme` on the element; `auto-size`'s
  checkbox toggles a custom property on it).
  `autoplay` deliberately reuses the `rail` variant rather than adding a new
  layout — it demonstrates timing, hover pause and the live theme switcher,
  not a layout. `fixed-header` reuses `list` under a fixed site
  header and demonstrates the scrolling contract: entries align to the
  on-screen band inset by the root's `scroll-padding-top`. Adding a variant
  means adding its example page, its entry in `examples/index.html` *and* its
  entry point in `scripts/build-examples.mjs` — the third is easy to forget
  and fails silently, leaving the page with no compiled `main.js` at all.
  `auto-size` also reuses `list` — it demos the `--tl-list-max-height: none`
  escape hatch with a checkbox toggling against the default window.
- **Examples use static markup, not JS-generated DOM.** Each
  `examples/*/index.html` hardcodes its own `<ul>` of dates and `<ul>` of
  slides (the same 10 entries across six of the eight pages —
  `list-alternating` carries its own longer, deliberately uneven set, because
  a layout whose rows size to their text needs content that actually varies);
  each `main.ts` never builds markup — the HTML IS the reference of the
  library's actual DOM contract (see README's Markup contract table), and a
  consumer copying an example should be copying real usage, not a demo-only
  DOM-builder abstraction. There used to be a shared
  `examples/shared/timeline.ts` with a `buildTimeline()` helper that injected
  this markup via `createElement` calls — it was removed for this reason.
  Don't reintroduce a shared JS DOM-builder for examples; if the 10-entry
  data ever needs to change, edit the `<li>`s in each of those six
  `index.html` files (a small `find`/`sed`, or a throwaway generation script
  you don't commit, is fine for doing that in one pass — just don't leave
  runtime example code depending on it). The two list pages are the exception
  worth knowing about: their date `<a>`s each carry an inline `<svg>` icon
  (pinned to the disc's grid cell by the stylesheet), so a bulk edit there has
  to preserve them, and `list-alternating`'s prose is not the shared set at all.
