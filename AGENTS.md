# AGENTS.md

timelinr-ts is a framework-agnostic TypeScript timeline slider: zero runtime
dependencies, one `Timelinr` class in [`src/timelinr.ts`](src/timelinr.ts),
CSS-driven animation, shipped as the `<timelinr-slider>` custom element.
[`README.md`](README.md) is the usage documentation; this file is the entry
point for agents changing the code.

## Workflow

1. Inspect the affected code, callers and tests. Start with the guidance for
   your task below.
2. Follow cross-links when a change spans domains. Reuse existing patterns
   and keep the change focused.
3. Add a regression test for every bug fix. Run the [checks](#checks) and
   report any gaps.

## Checks

Run focused checks while editing and the full set at HEAD before pushing.
Layout and styling changes also need a real-browser check (see
[testing](docs/knowledge/testing.md)).

```sh
npm test                   # vitest run (class + element) and the knowledge link check
npm run typecheck          # tsc --noEmit
npm run build              # build:lib + build:examples
npm run check:knowledge    # AGENTS.md and docs/knowledge links, anchors, reachability
npm run dev                # vite dev server, serves examples/ with live TS transform
```

- Run `npm run build:lib` before touching `dist/`, `vite.config.ts` or
  `tsconfig.build.json`.
- Run `npm run build:examples` after editing `examples/**/*.ts`,
  `examples/shared/style.css` or `styles/timelinr.css`, and commit the
  regenerated output (see [build and packaging](docs/knowledge/build.md)).

## Core rules

- Keep zero runtime dependencies and keep all animation in CSS: JS only
  toggles classes and writes custom properties derived from structure.
- The package is browser-only. `<timelinr-slider>` is the only public entry
  point; the `Timelinr` class stays internal.
- Resolve indices through `#dateLinks`, `#items` or `#dotButtons`, never
  through sibling position.
- Carousel and list variants use different ARIA models, and keyboard handling
  stays scoped to the widget.
- Theme colors must keep WCAG AA contrast against their background before a
  color change is committed.
- Examples are static markup documenting the real DOM contract; never
  generate their DOM from JS.

## Find guidance by task

| Task | Read |
| --- | --- |
| Change the class, element, options, events or ARIA | [Architecture](docs/knowledge/architecture.md) |
| Change a variant, CSS geometry, scrolling or theme colors | [Variants and styling](docs/knowledge/variants.md) |
| Add or edit an example page | [Examples](docs/knowledge/examples.md) |
| Write tests or verify layout in a browser | [Testing](docs/knowledge/testing.md) |
| Touch the build, `dist/` or package contents | [Build and packaging](docs/knowledge/build.md) |
| Use the slider in a page | [README](README.md) |

## Maintain knowledge

Update the relevant source in the same change. Behaviour and design
decisions go to [docs/knowledge](docs/knowledge/), usage, markup and options
to the [README](README.md), and user-visible changes to the
[CHANGELOG](CHANGELOG.md). Explain why and link to code or tests. Reserve
this file for global rules and navigation.

Keep `CLAUDE.md` as a one-line `@AGENTS.md` import for Claude Code.

Run `npm run check:knowledge` after editing these links.
