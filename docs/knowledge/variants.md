# Variants and styling

**Scope** — The five presentation variants in `styles/timelinr.css`: their
geometry, scrolling behaviour and contrast-checked theme colors.

**Related knowledge** — [Entry point](../../AGENTS.md) ·
[Architecture](architecture.md) · [Examples](examples.md)

**Source** — [`styles/timelinr.css`](../../styles/timelinr.css)

## Per-variant layout

The five variants are the presentation layer; `styles/timelinr.css` has one
block each, matched only by `[data-timelinr-variant='…']` — except that `list`
and `list-alternating` share one block plus a small override block, for the
reason set out in their bullets below. The original jQuery
Timelinr demos are **no longer the visual authority** — that goal went away
with 1.x's dotted-line strip, so don't reintroduce comparisons against
`csslab.cl` as a correctness argument. What survived from that work is the
chevron-mask technique, documented in the prev/next bullet below.

- **`rail`'s dates strip scrolls, and the progress line survives it — but only
  because the `ul` is not the box that scrolls.** The line is two
  pseudo-elements on the `ul` (`::before` track, `::after` accent fill), and
  those cannot be drawn over an `overflow-x: auto` row: a scroll container's
  reference box is only the *visible scrollport*, not the full scrollable
  content, so a `left/right` spanning line stops short of every entry scrolled
  out of view. The resolution is to put the overflow one level up, on
  `[data-timelinr-dates]`, leaving the `ul` an ordinary non-scrolling block
  whose box is its full content width — both pseudo-elements span all of it and
  scroll along with the dots. **The incompatibility is real and the rule still
  holds; it is narrower than it looks.** A spanning line and `overflow-x`
  cannot live on the SAME element. They can live on parent and child. (This
  replaced an earlier design in which rail could not scroll at all and traded
  the line away for a `flex` row below 640px — that fallback is gone, and the
  line now renders at every width.)

- **What made rail's scrolling safe is that the `ul`'s width is
  DETERMINISTIC.** It is `width: max(100%, calc(var(--tl-count) *
  var(--tl-date-min)))`, computed from the count the library already publishes,
  so every column is `ul-width / count` — `1fr` each while the strip fits, all
  exactly `--tl-date-min` once it doesn't — and the dot-centre arithmetic below
  holds unchanged in both regimes (measured in Chrome: fill within 0.01px of
  the active dot's centre, fitting and overflowing). **Do not "simplify" this to
  `width: max-content`.** That also widens the `ul`, but the columns then size
  to their text, and since the selected date is a third larger than the rest
  (`a.is-selected` sets `font-size: 1.375rem`) the entire strip would resize on
  every navigation. Geometry follows from the equal
  columns: dot `i` sits at the centre of column `i`, i.e. `(i + 0.5) / count`
  of the width, so the track runs **dot-centre to dot-centre** — inset
  `calc(50% / var(--tl-count))` at each end, width
  `calc(100% - 100% / var(--tl-count))` — not edge to edge, and the fill is
  that same width scaled by `index / max(1, count - 1)`. The `max(1, …)`
  guards a single-item timeline against dividing by zero; at count 1 the
  track width is itself 0, so the fill collapses to 0 rather than going
  negative. Getting the geometry wrong is invisible at index 0 (zero-width
  fill either way) and shows as a fill that stops short of or overshoots the
  active dot at middle indices — **measure the fill's right edge against the
  dot's centre with `getBoundingClientRect()`, don't eyeball it.**

- **`stack`'s dates column is a clipped viewport scrolled by a FIXED step.**
  The root is a `7rem 1fr` two-column grid (dates, then issues — both in the
  *same* single grid row, side by side, not stacked) with a fixed
  `height: var(--tl-height, 70vh)` and `padding-block: 2.25rem` for the
  top/bottom arrows. `[data-timelinr-dates]` gets `height: 100%; overflow:
  hidden` to be the clipping viewport. Inside it every date `a` has a **fixed
  height** (`--tl-date-step`, declared once on the stack root so the row
  height and the scroll math reference the same value) — fixed regardless of
  the active date's styling, which is load-bearing: if the active row were
  allowed to grow taller, `--tl-date-step` would stop matching the real
  per-row pixel height and the scroll position would drift further out of
  sync with every navigation. The column scrolls via
  `translateY(clamp(min(0rem, calc((3 - var(--tl-count,1)) * var(--tl-date-step))), calc((2 - var(--tl-index,0)) * var(--tl-date-step)), 0rem))`
  — unlike the issues panel's `-100% * index` (each slide *is* the full
  viewport), several rows are visible at once here, so the shift has to be in
  fixed steps, not a whole-container percentage. The `2 -` term keeps the
  active date ~2 rows down from the top once there is enough list above it;
  the `0rem` upper bound stops it pulling blank space in above the first
  date; the computed lower bound does the same at the tail. **The
  `min(0rem, …)` around that lower bound is a degenerate-count guard, the
  sibling of `rail`'s `max(1, …)`:** at count 1 or 2 the expression evaluates
  *positive* (`+6.5rem` / `+3.25rem`), exceeding the `0rem` upper bound;
  `clamp()` with MIN > MAX collapses to MIN, so the column would be pushed
  down by a constant offset at every index, leaving permanent blank space
  above the first date. Verify both boundary indices (`0` and `count - 1`)
  **and** a count of 1 and 2 after touching this — a formula that looks right
  at a middle index of a long list can still leak blank space or overshoot.
  `list` deliberately does **not** use any of this; see its bullet.

- **`stack`'s image height is a hardcoded cap, not derived.** The shared base
  gives slide images `width: 100%` + `aspect-ratio: 4 / 3`; the stack block
  overrides that with `width: auto; max-height: 11rem` (`8rem` when narrow),
  so the aspect ratio drives width from a capped height instead of the other
  way round. This exists because stack has a *fixed* overall height
  (`--tl-height`, default 70vh, minus `padding-block: 2.25rem`) shared by the
  dates and issues columns — an unconstrained image sizes itself from its own
  aspect ratio and can be taller than the issues column has room for, and
  because CSS grid auto-sizing is circular with the image's own size
  (percentage `max-height` doesn't reliably resolve here — verified by hand,
  it silently falls back to the image's unconstrained intrinsic size), the
  cap has to be a fixed length. `11rem` was picked to fit the `26rem`
  `--tl-height` used in `examples/stack/`; it does not auto-scale with a
  different `--tl-height`. If you change either value, re-measure via
  `getBoundingClientRect()` on the image vs. its `li` that the image no
  longer overflows the slide (overflow here silently eats the visual gap
  below the dates row and can look like "slides are broken/missing"). No
  other variant needs this: `rail` and `tabs` have no fixed height budget,
  and `list` hides images entirely (`[data-timelinr-issues] img { display:
  none }`) — its design is text plus the medallion rail, so don't
  "re-enable" them looking for consistency.

- **Both strips scroll, but the scrolling BOX is a different element in each,
  and that difference is load-bearing.** `rail` scrolls
  `[data-timelinr-dates]`; `tabs` scrolls the `ul` inside it. Each has a
  reason the other doesn't share: rail's `ul` must keep a full-content
  reference box for the progress line (see rail's bullet), and tabs' wrapper
  must stay unscrolled because it is the flex row holding the strip's scroll
  buttons — a button inside the scrolling box would scroll away with the pills
  it exists to reach. **Don't unify them.** Two places encode the split and
  both must move together if it ever changes: the `#strip` ternary in the
  constructor, and the one two-selector mask rule in section 2 of the CSS.

- **Only `tabs` gets scroll buttons, and the library creates them.** They are
  generated like the dots and for the same reason: whether a strip overflows is
  a runtime fact about width, so there is no moment at which an author could
  have written them into the markup. `rail` deliberately has none — its
  prev/next arrows already sit in the gutters at either end of the strip, and
  moving the selection scrolls the active date into view, so a second pair
  beside them would be two controls for one job. `destroy()` removes them.

- **The strip's overflow state is two classes on `[data-timelinr-dates]`, in
  BOTH variants** — `is-overflow-start` / `is-overflow-end`, written by
  `#syncStripOverflow()` from `scrollLeft` against `scrollWidth - clientWidth`
  with a pixel of slack at each end (sub-pixel layout otherwise pins the "more
  this way" fade on forever at the far end). They go on the wrapper even in
  `tabs`, where the wrapper is not the scrolling box, so that the CSS has one
  place to read the state and the JS one place to write it; `--tl-fade-s` /
  `--tl-fade-e` then inherit down to whichever box carries the mask. With both
  at `0px` the gradient is two hard stops at the edges and the mask is a no-op,
  so a strip that fits costs nothing. **happy-dom reports every scroll metric
  as 0**, so no test can observe this without stubbing the geometry — the tests
  that exist stub it deliberately and are tests of the state machine, not of
  the layout.

- **The strip's scroll buttons pass no `behavior` to `scrollBy()`.** The
  default defers to the element's computed `scroll-behavior`, which the CSS
  sets to `smooth` and the reduced-motion block forces back to `auto`. Passing
  `'smooth'` explicitly would override the CSS and animate for users who asked
  it not to, and would need a second, separate `prefers-reduced-motion` check
  in the JS to avoid it. Leave it off.

- **`list` is ONE ROW PER ENTRY, interleaved out of two DOM lists by
  `--tl-i`.** A row is `[ year | medallion ] [ title + body ]`, every entry is
  on screen at once, non-active rows are greyed and the active one carries an
  `--tl-accent` wash across both halves. Nothing translates and nothing is
  hidden. Everything in this bullet is true of `list-alternating` too — see
  its own bullet for the little that differs. Three things make that work, and
  each is load-bearing:
  - *`--tl-i` is why the library writes a second custom property.* The DOM
    contract keeps dates and slides in two separate index-parallel lists, so
    date `i` and slide `i` are in different subtrees; CSS alone cannot pair
    them, because the root carries only `--tl-index`/`--tl-count` and neither
    says which row a given `li` belongs to. The constructor therefore writes
    `--tl-i` (the plain list position) onto every `#dateLinks` entry and every
    `#items` entry, both lists' wrappers are flattened into the root grid with
    `display: contents`, and each side places itself with
    `grid-row: calc(var(--tl-i) + 1)`. This is inside the "JS only toggles
    classes and writes custom properties" invariant, not an exception to it —
    the value is derived purely from list position and carries no authored
    content. `destroy()` removes it from both lists, like everything else.
  - *The ROOT is the scroll container, not `[data-timelinr-dates]`.* It has to
    be: `display: contents` means the dates wrapper generates no box at all,
    so it can be neither a scroll container nor an overflow clip. `max-height:
    var(--tl-list-max-height, calc(var(--tl-visible, 5) * var(--tl-row, 5rem)));
    overflow-y: auto; scroll-behavior: smooth` lives on the root — the token
    replaces the whole computed window, so `--tl-list-max-height: none`
    auto-sizes the root (see the `auto-size` example) — and the container-scoped
    scrolling `#apply()` makes on the active date link still positions it,
    since the root is among the containers it moves. Native scrolling (not `stack`'s fixed-step
    `translateY`) because entry heights follow their text — measured 87.3px to
    109.8px across the ten example rows against a nominal `--tl-row` of 80px —
    and a fixed step desynchronises further with every navigation, exactly as
    `stack`'s own bullet describes. Consequence: **`--tl-visible` is an
    approximation, not an exact count.** Don't document or reason about it as
    an exact number of rows. Second consequence: the reduced-motion
    `scroll-behavior: auto !important` rule must name the **root**, or the
    list variants keep smooth-scrolling under `reduce`. The root is one of
    three boxes that rule has to name, and they are three different elements:
    the root (the list variants' scroller), `[data-timelinr-dates]` (`rail`'s),
    and `[data-timelinr-dates] > ul` (`tabs`'). Every `scroll-behavior: smooth`
    in the file is set by a more specific selector than that rule, which is why
    it needs `!important`. **Keep all three.** Dropping any one silently
    re-enables smooth scrolling for that variant under `reduce`.
  - *Prev/next are `position: sticky` here, not `absolute`.* This is the one
    variant family that overrides the shared base's positioning wholesale, and
    it follows from the bullet directly above: the root is the scroll
    container, and an absolutely positioned box inside a scroll container is
    laid out against that container's padding box and then scrolls away with
    the content. It shipped that way and the arrows rode the list clean out of
    the window — reproduced in isolation, a button's top moved exactly -600px
    across a 600px scroll. There is no other element to anchor to (the
    `display: contents` wrappers generate no boxes and the library adds no
    DOM), so the buttons go back into flow as grid items and stick. Two
    consequences worth knowing before editing them: a sticky box can only
    float within its own grid area, so they need an explicit
    `grid-row: 1 / span var(--tl-count, 1)` — auto-placement would drop them
    into a fresh implicit row below every entry and pin them to a strip of
    nothing — and `inset: auto` has to come first, because the base's
    `left`/`right`/`top: 50%` become sticky *constraints* and `overflow-y:
    auto` makes the root a horizontal scrollport too.
  - *Dimming is by COLOUR, not by the shared base's `opacity`.* The base fades
    non-selected slides to `opacity: 0.25`, which is right for a panel showing
    one slide at a time and wrong here, where every entry is permanently on
    screen and has to stay readable: 0.25 puts body text at roughly 1.7:1
    against `--tl-bg`. `list` overrides it to `opacity: 1` plus `color:
    var(--tl-muted)` — the exact treatment the date link on the same row
    already used, so the two halves match, and `--tl-muted` is a value already
    contrast-checked against every theme's `--tl-bg` (measured 5.30:1 to
    7.06:1). Don't "restore consistency" with the base here.
  - *History.* Before 2.0.1 this variant put the description in a separate
    panel *below* the dates rail and revealed it with `display: none` /
    `display: grid` on the slides. That is gone — the panel no longer exists
    as a separate visual region and no slide is hidden. If you find a comment
    or doc claiming `list` "reveals the active slide by `display`", it is
    stale; fix it rather than coding to it.

- **`list-alternating` is `list` with the rail in the middle — a VARIANT, not
  a modifier, and that was a deliberate reversal.** It shares the entire model
  above: every entry visible, no translation, nothing hidden, `--tl-i`
  interleaving, the root as scroll container, colour-not-opacity dimming,
  sticky arrows, click-to-select. What differs is only where things sit:
  - *Why a variant and not a `data-timelinr-alternate` / `alternate?: boolean`
    modifier.* It was first specified as an orthogonal setting for "the
    vertical variants". It cannot be one. Alternation means putting sibling
    entries on opposite sides of a shared rail, which requires two or more
    entries laid out at once — true only where every entry is on screen.
    `stack` shows ONE entry at a time beside a scrolling column of bare years:
    there are no visible siblings to alternate against, and the only
    multi-entry surface it has is a 7rem clipped column holding no entry text
    at all. Alternating there would zig-zag bare years inside a strip whose
    fixed `--tl-date-step` and `--tl-stack-rail-inset` clip-clearance both
    assume full-width rows, and would still not look like an alternating
    timeline, because the thing being alternated — the entry's text — is not
    in that column. So the feature is meaningful in exactly one place, and a
    boolean that is a documented no-op in half its stated scope is worse
    markup than a variant name. If someone asks for it on `stack` again, this
    is the reasoning; don't generalise it back into an option.
  - *How the shared CSS is factored.* Section 6 of `styles/timelinr.css` is
    written for BOTH variants    via `timelinr-slider:is([data-timelinr-variant='list'],
   [data-timelinr-variant='list-alternating'])`, and section 7 overrides only
   the difference. `:is()` takes the specificity of its most specific
   argument, so that pair is exactly as specific as the plain
   `timelinr-slider[data-timelinr-variant='']` it replaced — nothing else in
    the file shifted. The corollary is the trap: section 7's selectors **tie**
    with section 6's and win only on source order, so section 7 must stay
    below section 6. Don't duplicate section 6 per variant, and don't merge
    section 7 up into it.
  - *The geometry, and the one value it all comes from.* Three root columns,
    `[ content | --tl-alt-rail-col | content ]`, and TWO grid rows per entry
    (`2i + 1` for the year link, `2i + 2` for the title and body) because
    "year above its text" stacks two elements the DOM keeps in different
    subtrees. Both halves of an entry span the rail column (`1 / 3` on the
    left, `2 / 4` on the right) rather than stopping beside it — that is what
    makes the rail continuous, since the line is a background painted on each
    half. `padding-inline: 0` and `column-gap: 0` on the year link are
    load-bearing: they make the link's own medallion track coincide with the
    root's rail track, so the disc's centre is `rail / 2` from the facing edge
    on both sides, and the rail line is anchored the same `rail / 2` in from
    that same edge using the 4-value `background-position` syntax (a
    `calc(100% - …)` would resolve its percentage against box − image, not the
    box). Body text is held off the rail by exactly one rail track of padding
    on the far side. Measured at index 0, 4, 5 and 9: rail centre, disc centre
    and both background lines all at 591.00px, delta 0.00. This is the
    alignment lesson applied — change `--tl-alt-rail-col` and all six move
    together; there is no measured `left`/`right` in the block.
  - *Alternation is `:nth-child()` parity, not `--tl-i`.* `--tl-i` is a value
    and CSS has no selector that branches on a custom property's parity (style
    container queries match exact values, so it would take one query per
    index). The mirror needs three non-numeric switches — which columns the
    entry spans, the order of the two tracks inside the year link, and which
    edge the text and rail line anchor to — none of them expressible as
    arithmetic on `--tl-i` however it is written. Parity is safe where an
    index would not be: the "derive an index through `#dateLinks`/`#items`,
    never from sibling position" invariant is about identity, and this asks
    only "same side as my neighbours or the other one". `--tl-i` keeps its
    real job here — which row an entry occupies. The markup contract (both
    `ul`s hold the same number of `li`s in the same order) is what guarantees
    the two sides agree on parity; if that contract is ever loosened, this
    breaks before anything else does.
  - *Gated on the root NOT carrying `data-timelinr-narrow`.* Two alternating columns of prose are
    unreadable on a phone. The narrow fallback is not a second layout to
    maintain: section 7 simply does not apply, so `list-alternating` renders
    as `list`, whose own narrow tuning in section 8 already names both
    variants. `--tl-row` is also raised to `9rem` there, because an entry is
    two rows tall and `--tl-visible` multiplies it.

- **Icons are inline `<svg>`s inside the date `<a>`, never on the slide.**
  The medallion is the disc pseudo-element `a::before` plus a real `<svg>`
  child of the date link; the stylesheet pins both to the same grid cell
  (row 1, column 2 — column 1 on even rows of `list-alternating`) and tints
  the glyph with `color: var(--tl-bg)`, so any `stroke`/`fill="currentColor"`
  icon picks up the theme. The svg must be authored inside the date link (see
  `examples/list/index.html`): it is a grid item OF that link's internal grid,
  and an element placed in a slide `<li>` could never participate in it — same
  subtree logic as the old custom-property rule, just structural instead of
  inheritance-based. An `<a>` without an `<svg>` renders no glyph; there is no
  default icon and no icon set ships with the library — deliberate, and what
  keeps the zero-dependency, single-stylesheet shape intact.

- **Prev/next are chevron masks, absolutely positioned, placed per variant.**
  The icon is a data-URI SVG chevron (adapted from
  [Lucide](https://lucide.dev), ISC licensed) applied as a CSS `mask-image`
  rather than an embedded `<svg>` or three real elements — `mask-image` lets
  the shape tint via `background-color` (`--tl-muted`, `--tl-accent` on
  hover) like every other themed color here, and needs zero markup change.
  This is the same tinting-by-mask trick the list variants' medallion used
  before icons became inline SVGs. Four separate data-URIs exist
  (left/right/up/down) and which pair applies is pure CSS: the shared base
  sets left/right, and one rule pair in the `stack` block — whose selectors
  name `stack` plus both list variants — overrides to up/down for the three
  variants whose dates run vertically. Don't consolidate them into one shape
  plus `transform: rotate()`; the variants also differ in *position*, not just
  icon rotation, so they are already separate rule blocks. **The whole shared
  block is deliberately unguarded by variant** — positioning, mask, hover and
  disabled states apply to any prev/next button in any variant, and the variant
  blocks only layer placement and icon direction on top. The consequence to keep
  in mind: `rail` and `stack` reserve a gutter for their arrows
  (`padding-inline` / `padding-block` on the root) but `tabs` has no root
  padding at all, so arrows added there float over the content. That is
  acceptable because it isn't designed with arrows — but don't "fix" it by
  guarding the shared block, which would strip the icon and positioning from
  every consumer who does want them. The list variants are the one place the
  shared *positioning* is overridden outright rather than layered on: they
  make the buttons `position: sticky` grid items, because their root is the
  scroll container and `absolute` scrolls away with the content (see `list`'s
  bullet). They float over the entries too, and answer it with an opaque
  circular chip rather than a gutter. Placement: elsewhere the buttons are
  `position: absolute` against `<timelinr-slider>` (which is why the root has
  `position: relative`); the shared default is the left/right edge pair,
  vertically centred; `rail` overrides it to a `2.25rem` circular pair at
  `top: 1.5rem` sitting in the root's `padding-inline: 3rem` gutters (which
  exist only to clear those arrows; when the root is NARROW the gutters drop
  to the base `1.25rem` edge padding along with
  the floating); `stack` moves them to `top: 0` / `bottom: 0`, horizontally
  centred, cleared by the root's `padding-block: 2.25rem` (if you resize the
  arrows, re-check that padding still clears them). Edge anchoring only looks right while the slide
  is a single row (image beside text, wide); once content stacks, the narrow
  block switches the arrows to `position:
  relative` (in flow below the slide) — **scoped to
  `[data-timelinr-variant='rail']`**, since it is the only variant with edge
  arrows, and stack's top/bottom pair never overlaps the stacked image. Don't
  drop that scoping without re-checking a narrow box. The button's own text content
  (`‹`/`›` in the example markup) is collapsed via `font-size: 0` purely to
  keep it simple (no wrapper span, no text-indent hack); it isn't for
  accessibility — `aria-label` already wins the accessible-name computation
  over text content regardless of how that text is hidden, so consumers must
  still set `aria-label` (e.g. `aria-label="Previous"`) themselves.
