# Build and packaging

**Scope** — The library build, `dist/` output, published package contents
and the committed example build.

**Related knowledge** — [Entry point](../../AGENTS.md) ·
[Examples](examples.md)

**Source** — [`package.json`](../../package.json) ·
[`scripts/build-element.mjs`](../../scripts/build-element.mjs) ·
[`scripts/build-css.mjs`](../../scripts/build-css.mjs) ·
[`scripts/build-examples.mjs`](../../scripts/build-examples.mjs) ·
[`tsconfig.build.json`](../../tsconfig.build.json) ·
[`vite.config.ts`](../../vite.config.ts)

## Build and packaging invariants

- `examples/` is not part of the published package (`package.json#files` is
  `dist` + `styles` only) — don't wire example code into the library build —
  but unlike a typical build artifact, its compiled output IS committed:
  `examples/*/main.js` (bundled+minified via `scripts/build-examples.mjs` /
  esbuild, `format: 'iife'`, no runtime imports) and
  `examples/assets/{timelinr,style}.min.css` are what the example HTML files
  actually reference, so the examples work by opening them through any plain
  static file server — not just `vite dev`. `main.ts` / `shared/style.css`
  remain the source of truth for editing; **after changing either, or
  `styles/timelinr.css`, run `npm run build:examples` and commit the
  regenerated output** — nothing regenerates it for you, and stale output
  silently drifts from the source.
- The library build is `tsc -p tsconfig.build.json --emitDeclarationOnly`
  (declarations) + `scripts/build-element.mjs` (the self-contained element
  bundle, via esbuild) + `scripts/build-css.mjs`, chained in
  `npm run build:lib`. There is NO Vite lib build — see the element
  entry-point rule in [Architecture](architecture.md) for why. `dist/*.d.ts` are declaration-only (type signatures,
  no implementation) — that's the entire reason they're there:
  `package.json#types` points at `dist/element.d.ts` so TypeScript consumers
  get autocomplete/type-checking on `<timelinr-slider>` and the element's
  methods. They are not, and must never become, a copy of the `.ts` source.
- `dist/timelinr.css` (minified, via `scripts/build-css.mjs`) is what
  `package.json#exports["./styles/timelinr.css"]` actually resolves to.
  `styles/` is deliberately NOT in `package.json#files` — the published
  package contains only `dist/` (the unminified source stylesheet stays in
  the repo for development but does not ship). Don't re-add `styles` to
  `files`. If you rename or move either CSS file, update both the export map
  entry and `scripts/build-css.mjs`'s entry point together.
