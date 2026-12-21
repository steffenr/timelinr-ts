# Architecture

**Scope** — The runtime model of the `Timelinr` class and `<timelinr-slider>`
element: rendering, DOM contract, options, accessibility and generated UI.

**Related knowledge** — [Entry point](../../AGENTS.md) ·
[Variants and styling](variants.md) · [Testing](testing.md)

**Source** — [`src/timelinr.ts`](../../src/timelinr.ts) ·
[`src/element.ts`](../../src/element.ts) ·
[`src/options.ts`](../../src/options.ts) ·
[`src/types.ts`](../../src/types.ts) ·
[`src/registry.ts`](../../src/registry.ts)

## Core invariants

- **All animation is CSS, not JS.** The class only ever toggles `.is-selected`
  and writes custom properties: `--tl-index` / `--tl-count` onto the root
  (`src/timelinr.ts#apply`), and `--tl-i` — the item's own list position —
  onto each `#dateLinks` and `#items` entry once in the constructor (see
  [the list variant](variants.md) for why). `styles/timelinr.css` does the
  transitions via `transform`/`opacity`. Never add JS-driven animation (rAF, timers moving
  pixels) — it belongs in CSS. The line to hold is that a written property is
  derived from *structure* (a position, a count), never from authored content:
  the moment JS starts publishing a value it read out of the consumer's
  markup, it has become a DOM-builder.
- **Strict DOM contract.** `#dateLinks` and `#items` are built once in the
  constructor via `querySelectorAll` and assumed to be index-parallel — item
  `i` in `#dateLinks` corresponds to item `i` in `#items`. Any code that
  derives an index from the DOM (click handlers, keyboard nav) must resolve
  through one of these two arrays (e.g. `#dateLinks.indexOf(link)`), not by
  recomputing position from `parentElement.children` — the arrays are the
  single source of truth for index membership.
- **One idempotency guard, and the class is INTERNAL.** `<timelinr-slider>`
  (`src/element.ts`) is the only public entry point; `autoInit()` is GONE and
  `src/index.ts` no longer exists — `package.json` maps `.` straight to
  `dist/timelinr.element.js`. The `Timelinr` class stays in
  `src/timelinr.ts` as an implementation detail of the element (tests import
  it directly from there). The `initialized` WeakSet lives in
  `src/registry.ts`, not as a private of `timelinr.ts`: the constructor marks
  the root, `destroy()` clears it, and the element's `connectedCallback`
  consults it, so a redundant connect can never stack a second instance.
  Don't move it back to a module private.
- **`optionsFromAttributes()` (`src/options.ts`) is the single parser for
  the five scalar option attributes** (`start-at`, `arrow-keys`, `autoplay`,
  `autoplay-direction`, `autoplay-pause`). Precedence in the constructor's
  merge block: explicit option wins over parsed attribute wins over default
  (only the element passes options today — its resume/rebuild paths set
  `startAt`). Deliberately NOT parsed there:
  `variant`/`orientation`, whose cross-derivation and write-back ownership
  are `resolveLayout()`'s job and cannot be a plain merge. Clamping
  (`startAt ≥ 1`, `autoPlayPause ≥ 500`) happens ONLY at this markup
  boundary; programmatic callers get what they asked for. Invalid values warn
  and fall back — never throw; these values come from CMS fields.
- **The element entry point is side-effectful by design.**
  `src/element.ts` calls `customElements.define()` at module scope (guarded
  with `customElements.get()` against double registration), which makes it
  Node-unsafe — the whole package is browser-only now. Two rules keep it
  alive and correct: `"sideEffects"` in package.json MUST list BOTH
  `./dist/timelinr.element.js` AND `./src/element.ts` (esbuild applies that
  list to this repo too: with the src path missing, the examples' bare
  `import '../../src/element'` gets stripped and the element silently never
  registers on the example pages), and `scripts/build-element.mjs` must keep
  bundling the element as ONE self-contained file — hosts load it with a bare
  `<script type="module">`; Vite multi-entry lib mode was tried here and
  rejected because Rollup extracts a shared chunk, turning every output into
  a stub importing it. There is NO Vite lib build anymore;
  `vite.config.ts` is dev-server-only. Element behaviours worth keeping on
  any refactor: it does not throw on missing children (retry once in a
  microtask, then warn); a DOM move caches `{index, playing}` on
  disconnect and restores on reconnect instead of resetting; an attribute
  change after init rebuilds but carries the current index across (editing
  `autoPlayPause` must not snap back to slide 1). ONE exception: when
  `data-timelinr-autoplay` ITSELF is the attribute that changed, the new
  value drives playback (on → play, off → pause) — it is a runtime toggle
  for playgrounds/CMS switches, and the old live-state-wins reconcile made
  it a silent no-op. Every other rebuild still carries playing state;
  attributes firing before
  `connectedCallback` (upgrade time) hit the `#instance == null` guard; the
  instance reference is dropped BEFORE destroy() in both teardown paths,
  because destroy() reverts the library-written variant attribute and that
  synchronously re-fires attributeChangedCallback. The
  `playing` getter on the class exists FOR the element's resume logic —
  without an "is the interval live" signal it could not distinguish a
  genuinely playing slider from a merely autoplay-configured one.

- **Options merge with `defaults`** (`src/types.ts`). Adding a
  `TimelinrOptions` field means updating `defaults`, the constructor's merge
  block in `src/timelinr.ts`, and — if the option is configurable from
  markup, which every scalar one is — a branch in `optionsFromAttributes()`
  (`src/options.ts`) plus its attribute table row in README. The type of
  `#opts` stays `Required<TimelinrOptions>`.
- **`#opts.autoPlay` is live state, not just an initial flag** — `play()` and
  `pause()` mutate it, and the mouseenter/mouseleave handlers (always attached,
  regardless of the constructor's initial `autoPlay` value) read it to decide
  whether hovering should resume the timer. Don't reintroduce a version that
  only starts autoplay from the constructor option.
- **ARIA is owned unconditionally by the library, but WHICH ARIA depends on
  the variant.** There are two models, chosen once in the constructor by
  `LIST_VARIANTS` and remembered as `#carousel`:
  - *Carousel* (`rail`, `stack`, `tabs`): `role="region"` +
    `aria-roledescription="carousel"` on the root; `role="group"` +
    `aria-roledescription="slide"` + a positional `aria-label` ("3 of 10") on
    each slide; `#apply()` sets `aria-hidden` on every inactive slide.
  - *List* (`list`, `list-alternating`): `role="region"` on the root and
    nothing else — it is not a carousel; `role="list"` on the issues `ul`
    (via `#itemsList`, taken from `#items[0].parentElement`, never a fresh
    `querySelector`); `role="listitem"` on each entry; and **`aria-hidden` is
    never set**.

  The split is not cosmetic. Those two variants put every entry on screen at
  once, permanently readable, so the carousel model was wrong twice over and
  shipped as a real bug: nine of ten *visible, non-zero-height* rows carried
  `aria-hidden="true"`, i.e. a screen reader user got one row of ten, and each
  row was announced as slide "N of M" when a sighted user reads it as one item
  of a list. `role="list"` has to be explicit because both variants flatten
  the wrapping `ul`/`li` with `display: contents`, which strips the native
  list role. If you add a variant, decide which set it belongs to and put it
  in `LIST_VARIANTS` or not — don't reintroduce a single unconditional model.

  Everything else about the old rule still holds: these attributes are
  library-only, so the set/remove stays unconditional (no `hasAttribute`
  gating, no ownership tracking — that is `variant`'s job, see the bullet
  below), and `destroy()` must strip every one of them, `role="list"` on the
  `ul` included. The visually-hidden `aria-live="polite"` status div
  (`this.#status`, appended to root, updated by `#apply()`) is shared by both
  models and also removed by `destroy()`.
- **Clicking a slide selects it — but only under the list variants.**
  `#onIssuesClick` is attached to `[data-timelinr-issues]` when `#carousel` is
  false, and resolves its index through `#items.findIndex(...)` — the array,
  as the DOM-contract invariant above requires — not from sibling position.
  It bails on anything the consumer put in a slide that is interactive in its
  own right (`a[href]`, `button`, `[role="button"]`, `label`, `summary`, and
  `isTypingTarget`), because a link inside a slide was put there to be
  followed. It exists only for those variants because everywhere else all but
  one slide is clipped out of view, so there is nothing to click. The CSS
  counterpart is `cursor: pointer` on non-selected list entries. `destroy()`
  removes the listener unconditionally (a `removeEventListener` for a listener
  that was never added is a no-op), so it cannot drift out of step with the
  constructor's condition.
- **`data-timelinr-variant` is the one attribute the library writes back, and
  its write-back IS ownership-tracked** — the deliberate opposite of the ARIA
  rule directly above. `resolveLayout()` (`src/timelinr.ts`) cross-derives the
  pair so either attribute alone is enough markup: an explicit variant wins,
  else vertical → `stack` / anything else → `rail`; an explicit orientation
  wins, else it comes from `VARIANT_ORIENTATION`. The resolved variant is then
  written onto the root, because every layout rule in `styles/timelinr.css`
  keys off `[data-timelinr-variant='…']` and a page authored with only
  `data-timelinr-orientation` would otherwise match nothing.
  `#ownsVariantAttr` records whether the constructor's value differed from
  what was already there, and `destroy()` removes the attribute only if so.
  Ownership tracking is right here and wrong for ARIA for one reason: ARIA
  attributes are library-only, so an unconditional set/remove can never
  destroy consumer markup, whereas `variant` is author-authorable and an
  unconditional `removeAttribute` in `destroy()` would silently delete a hand
  written attribute. Don't "simplify" either one into the other's shape.
  Corollary: **no CSS rule may key off the orientation attribute.**
  Orientation is an input the library reads and never writes back, so a page
  carrying only a variant has no orientation attribute at all. Orientation's
  entire runtime job is choosing which arrow keys navigate (`#onKeydown`).
- **Dot buttons are generated even though slide content never is.** The
  constructor builds one `<button data-timelinr-dot>` per entry into
  `[data-timelinr-dots]` and `destroy()` empties it again; the examples, by
  contrast, hardcode every date and slide (see [Examples](examples.md)).
  These are not in tension: a dot carries no authored content — it is a pure
  projection of the date list, down to its `aria-label`, which is copied from
  the corresponding date link's text. There is nothing for a consumer to
  write, and asking them to hand-maintain a parallel third list that must stay
  index-aligned with the other two would be a contract worse than generating
  it. Dates and slides are the opposite: they *are* the content. Keep the
  line there — generate projections of existing content, never content.
  `#dotButtons` is also the index source of truth for `#onDotsClick`, exactly
  as `#dateLinks` is for `#onDatesClick`.
- **Keyboard nav is scoped to the widget.** `#onKeydown` bails unless
  `document.activeElement` is inside `#root` (in addition to the
  `isTypingTarget` guard for text inputs nested in slide content). This is
  deliberate: a `window`-level listener with no focus check would let every
  `Timelinr` instance on the page react to the same arrow-key press
  simultaneously, and would hijack arrow keys anywhere on the page. Tests
  must `.focus()` an element inside root before dispatching a keydown.
- **Theme colors are contrast-checked, not just chosen for looks.** Every
  `--tl-fg`/`--tl-muted`/`--tl-accent` meets WCAG AA (4.5:1) against its
  theme's `--tl-bg` — verified by hand via the WCAG relative-luminance
  formula, not a linter. If you change a theme color, recheck it against
  `--tl-bg` before committing. Two follow-on rules about *which* pairings
  actually need their own measurement:
  - **A foreground/background swap needs no new check.** `tabs`' active pill
    paints `--tl-bg` text on a solid `--tl-accent` fill — the inverse of the
    accent-on-background pairing already on record. The WCAG ratio is
    `(L_lighter + 0.05) / (L_darker + 0.05)`, which is symmetric under the
    swap: the number is *identical*, not merely similar. That is also why
    there is no `--tl-accent-fg` token — `--tl-bg` on `--tl-accent` inherits
    the verified ratio for free, so don't reintroduce one.
  - **A `color-mix()` wash does need its own check**, because it composites a
    genuinely different background color, not a swap of two known ones.
    `stack`'s active-year pill (`--tl-accent` 12% over `--tl-bg`) and `list`'s
    active row (10%) are the two, and `list`'s row now carries **two**
    different text colors over that one wash, so both need measuring:
    - `--tl-accent` on the wash (the year, left half): light 4.92, dark 6.16,
      ocean 4.89, forest 4.67, sunset 4.70.
    - `--tl-fg` on the wash (the title and body, right half — this pairing
      arrived with the one-row redesign): light 15.06, dark 13.19, ocean
      10.62, forest 9.06, sunset 9.53.
    - `stack`'s pill, `--tl-accent` on its 12% wash: forest 4.54, sunset 4.57.
    - Non-active `list` rows are `--tl-muted` on plain `--tl-bg`: 5.30 to
      7.06 across the five themes.
    - `list-alternating` needs **no new measurement**: it reuses the same three
      pairings unchanged (verified in the browser — the same 10% wash, the
      year in `--tl-accent`, title and body in `--tl-fg`, non-active rows in
      `--tl-muted` at `opacity: 1`). It introduces no colour of its own. Adding
      a variant that only re-places existing colours is the one case where the
      rule above does not demand a fresh check — but confirm that is actually
      what it does before skipping it.

    All pass AA. **The accent-on-wash row is the thin one** — forest 4.67 and
    sunset 4.70 sit a few hundredths above 4.5 — so changing a theme's
    `--tl-accent` or `--tl-bg`, or nudging either mix percentage, means
    re-measuring the composite, not just the plain accent-on-background pair.
    The `--tl-fg` figures have room to spare and are not the constraint.
- **The slide `translateX`/`translateY` percentage is `-100% * index`, never
  divided by `--tl-count`.** This drives `rail` and `tabs` (`translateX`) and
  `stack` (`translateY`); `list` does not translate its panel at all (see its
  bullet). `[data-timelinr-issues] > ul` has no explicit width/height of its
  own (`rail`/`tabs`) or is `height: 100%` of its fixed-height grid cell
  (`stack`) — either way its *own* reference box is exactly one slide's
  size, because each `li`'s `flex: 0 0 100%` resolves against that same box.
  A percentage transform is relative to the transformed element's own
  reference box, so `-100% * index` already equals "move left/up by `index`
  full slides" — dividing by `--tl-count` shrinks that by a further factor of
  `count`, moving only `1/count` as far as it should. This was a real,
  shipped bug: at `index = count-1` the slide barely moved at all, so a
  screenshot at index 0 or 1 looks fine and the bug only shows up at higher
  indices — **when touching this transform, verify at `index = count - 1`
  (e.g. `goTo(count - 1)` then screenshot/`getBoundingClientRect()`), not
  just index 0/1.** No test in `tests/timelinr.test.ts` catches this class of
  bug: happy-dom simulates the DOM but doesn't run real layout, so it can't
  compute an actual `transform` or `getBoundingClientRect()` value — these
  tests only ever assert `.is-selected`/`aria-*`/index bookkeeping, which
  stays correct even when the visual position is wrong.
- **Keeping the active entry in view is internal-first, page-last.**
  `#apply()` → `#scrollDateIntoView()` never calls `scrollIntoView()`; it
  aligns the WHOLE entry (link ∪ item on the list variants) to each internal
  container's ON-SCREEN band (box ∩ viewport, inset by that container's
  computed `scroll-padding-*`), oversized entries head-first like native
  `nearest`. Only a USER-initiated navigation may then move the PAGE, by the
  least amount that fits the entry into the viewport band inset by the ROOT's
  `scroll-padding` — autoplay and the initial `startAt` apply never touch it,
  and `goTo()` still runs the correction when re-selecting the already-active
  entry. Tests stub geometry (happy-dom has none); the layout itself is
  browser-verified only.

- **The narrow/wide layout switch keys off the COMPONENT's width, not the
  viewport's.** A `@media (max-width: 640px)` query cannot distinguish a
  full-width rail from the same rail inside a 400px card, so both former
  media blocks (the `list-alternating` wide layout and the shared narrow
  tuning) are keyed off a `data-timelinr-narrow` attribute that
  `#narrowObserver` (a ResizeObserver on the root, threshold `NARROW_MAX =
  640` in `src/timelinr.ts`) writes and `destroy()` removes. CSS container
  queries were evaluated first and rejected: an `@container` rule can never
  style its own container, and both blocks style the ROOT (the
  list-alternating grid, rail's gutters, list's `--tl-visible`).
  Measurement-driven state follows the `#syncStripOverflow` precedent and
  stays inside the "JS only toggles classes and writes custom properties"
  invariant — the attribute is derived from geometry, never content. Without
  ResizeObserver the attribute never appears and every variant renders wide
  (the pre-2.1 default). The base rule also carries the edge-spacing tokens
  `--tl-pad-block: 1.25rem` / `--tl-pad-inline: 2rem` — the component paints
  `--tl-bg`, so flush content read as cramped against a contrasting page;
  variant blocks override where their chrome needs more (rail `3rem` gutters,
  stack `2.25rem` block), and absolutely-positioned arrows resolve against
  the padding BOX, so the padding does not push them inward.
