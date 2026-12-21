# Testing

**Scope** — The vitest suite, its fixtures, and real-browser verification for
layout work.

**Related knowledge** — [Entry point](../../AGENTS.md) ·
[Architecture](architecture.md) · [Variants and styling](variants.md)

**Source** — [`tests/timelinr.test.ts`](../../tests/timelinr.test.ts) ·
[`tests/element.test.ts`](../../tests/element.test.ts) ·
[`vitest.config.ts`](../../vitest.config.ts)

## Testing conventions

- Two files, vitest + happy-dom. `tests/timelinr.test.ts` exercises the
  `Timelinr` class directly (imported from `../src/timelinr` — it is internal
  now, tests are allowed to reach it) and verifies JS state (index, classes,
  ARIA, events); `tests/element.test.ts` covers the attribute parser and the
  `<timelinr-slider>` lifecycle through the custom element API. Neither can
  catch a CSS/layout bug like the transform one in
  [Variants and styling](variants.md); those need an actual
  browser check.
- `vi.useFakeTimers()` runs in `beforeEach`; advance autoplay with
  `vi.advanceTimersByTime(...)`, never a real `setTimeout`/sleep.
- Build fixtures with the local `buildRoot(orientation, count, variant)`
  helper rather than hand-writing markup, so fixtures stay aligned with the
  real DOM contract. `orientation` and `variant` are typed `string | null` and
  passing `null` omits that attribute entirely — that is how the
  variant/orientation cross-derivation gets exercised, since a fixture with
  neither attribute is a real case, not a malformed one. (`count` is a plain
  `number` defaulting to `4`; it accepts omission but not `null`.)

### Browser verification is the only safety net for layout

happy-dom runs no layout, so every geometry invariant in
[Variants and styling](variants.md) (`rail`'s track
and fill, `stack`'s clamp, the `-100% * index` transform, `list`'s one-row
interleave) is verifiable *only* by opening the page in a real browser. That
makes the measuring itself load-bearing, and it has four sharp edges that cost
real time on this project. Each one produces a plausible-looking wrong number,
not an error, so a check that hits one reads as a passing check:

1. **Probe only in a focused, foreground tab.** Chrome returns *computed*
   rather than *used* values from `getComputedStyle` /
   `getBoundingClientRect` in background tabs and iframes. A correct
   `transform` reads back as the identity matrix under those conditions —
   indistinguishable from a transform that genuinely isn't applying. Bring
   the tab to the front and focus the window before measuring.
2. **Don't trust `getComputedStyle(el, '::before' | '::after')` on a
   transitioning property.** Measuring `rail`'s fill width mid-transition
   reported both `0px` and the full width for the same, correctly painted
   element. Pseudo-element readback during an in-flight transition is
   unreliable; measure real elements' rects, or wait out `--tl-speed` first.
3. **Don't believe a screenshot about a resize.** The screenshot tool's
   raster output has failed to change across a window resize even though the
   page's real layout did — so a responsive check "verified" from an image
   can be verifying the old viewport. Confirm the viewport actually changed
   with `window.innerWidth` and live DOM rects before reading anything into
   the picture. (The failure also runs the other way: `resize_window` has
   returned success while `window.innerWidth` stayed put, i.e. the page never
   resized at all. Same check catches both.)
4. **The automation tab may produce no animation frames at all.**
   `requestAnimationFrame` never ticks there — measured: 0 callbacks in
   300ms. Everything that depends on frames advancing therefore silently
   never runs: CSS `scroll-behavior: smooth` never progresses (so
   `scrollTo()` is a no-op and `scrollTop` stays where it was), and
   **CSS transitions never leave their start value**, so
   `getComputedStyle(...).backgroundColor` on a just-selected element reports
   `transparent` forever — a wrong answer that looks exactly like a rule that
   isn't applying. Confirm with a rAF tick count before trusting any
   motion-dependent check. The workarounds that do work: inject
   `transition: none !important` before reading a settled colour, and set
   `scroll-behavior: auto` before asserting on scroll position. Anything that
   genuinely requires animation to complete cannot be verified here — say so
   rather than reporting a number you could not observe.

**The alignment lesson.** Where a decoration must line up with an element
placed by a *different* layout system — a grid-placed box, or the edge of a
clipped container — derive both from one custom property, or make the
decoration a participant in the same layout. **Never hand-tune an absolute
offset against it.** This has cost real time twice: `list`'s medallion had a
disc at 96px, a `left: 4.6rem` glyph at 82.4px and a `left: 5.5rem` rail line
at 89px — and, because the disc's `justify-self` was left to resolve, the year
text was displaced out of column 1 as well. **Four** misaligned participants on
four different axes, not three, so glyphs poked outside their disc and the line
missed it entirely. The disc's 96px is worth remembering as its own trap: it
had no `justify-self`, and `justify-self: normal` resolves to `stretch`, which
falls back to `start` for a definite-width item — so the 2rem disc sat at the
`2.5rem` column's *start* (12 + 56 + 12 = 80, + 16 = 96), not its centre. 100px
is the correct **post-fix** number, which is what a measurement of today's code
returns; a report claiming the disc was already at 100px before the fix, or
that it "was never the misplaced participant", is describing the fixed code and
is wrong about the bug. The second case: `stack`'s dot and rail line drifted
apart the same way. Both are now single
properties (`--tl-rail-x`, `--tl-stack-rail-inset`) that every participant
reads, which is why a responsive override there restates *track values only*
and never a measured `left`/`right`. A hand-tuned offset is correct at exactly
one font size, one zoom level and one breakpoint, and nothing tells you when
it stops being.
