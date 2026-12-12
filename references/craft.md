# Craft rules — rendering, performance, accessibility

These were measured on real hardware for akashjames.com (Nov–Dec 2026: a Pixel 10, a laptop
without graphics acceleration, Macs). Headless Chrome showed none of the failures, so don't
trust a desktop screenshot as proof.

## Rendering
- **No blend modes on large or stacked layers by default.** On a Pixel 10 (PowerVR GPU,
  Chrome over ANGLE/Vulkan) `mix-blend-mode` drew a photo as a flat silhouette and blanked
  whole cards; a Mac GPU painted flat colour behind a light layer. Use plain translucent
  layers (opacity, rgba, `color-mix()`) for lights, tints and gels. If a blend is worth it on
  desktop, switch it off under lite rendering.
- **Lite rendering.** On touch devices and machines whose WebGL renderer is software-only,
  put a class on `<html>` (`is-lite`) and drop the heavy stack: fewer full-screen layers, no
  blend modes, no `backdrop-filter`. The full stack overflowed the phone's tile memory
  ("tile memory limits exceeded") and left rectangles blank. Provide a `?stage=full|lite`
  override for testing. Don't ship a prerendered snapshot with the device class baked in.
- **Never change or transition a colour every element inherits** (a theme ink on `html` or
  the root, faded over 0.8 s). It restyles and repaints the whole page each time and caused
  the visible "banner glitch". Each section carries its own ink, set once; only fixed layers
  update when the active section changes.

## CSS resets
- Write root resets at zero specificity: `:where(.xx-root) a { color: inherit; }`, not
  `.xx-root a { … }`. The second form (0,1,1) beats a single component class (0,1,0), so a
  button's own colour silently loses and you get pale text on a bright plate. Two of three
  test builds shipped that bug before review.

## Motion and the idle page
- An idle page should draw nothing. Decorative loops (shimmer, bob, wobble, glints) are
  finite and replay when the element comes on screen: a shared IntersectionObserver toggles
  `is-onscreen`, and the CSS animation runs only under that class. An endless loop makes the
  browser redraw the whole screen forever (measured: a hero redrew 60×/s untouched).
- Continuous behaviour (countdowns, meters) runs only while in view and pauses when the tab
  is hidden.
- **Native scrolling.** Don't smooth the wheel in JS (Lenis `smoothWheel: false`); it
  stutters whenever the main thread is busy. Scripted `scrollTo` is fine.
- One rAF loop for every scroll-driven visual, woken by `scroll`/`resize`, sleeping when no
  subscriber is still easing. Handlers write styles on refs, and only when the value changed.
- Animate `transform`, `opacity`, `clip-path`. Screen shake is translate-only.
- `prefers-reduced-motion: reduce` turns off slams, shakes, cut-ins, sway, counters; the page
  stays complete and readable.

## Assets
- Fonts self-hosted as woff2 with their licence file (a strict CSP `font-src 'self'` breaks
  external fonts in production while dev works fine). Get woff2 from the Google Fonts CSS2 API
  with a modern browser User-Agent or the font's GitHub releases.
- Images as WebP/AVIF with width/height set and lazy loading. Draw bursts, barcodes,
  splatters, notation in SVG — no stock clip-art, no emoji as icons.
- Video scrubbed by scroll should be an image sequence, not a seeking `<video>`.

## Accessibility and layout
- Works and looks intentional at 1440×900, 768×1024 and 390×844 (phones are first-class;
  also try 360×740 and landscape for chat UIs).
- Body text ≥4.5:1 against whatever is behind it — check text over imagery and over bright
  inks; use scrims or plates.
- Every interactive element is keyboard-reachable with a visible focus style (a thick
  outline in the world's highlight colour). Drag interactions need a button alternative
  (tear strip, sticker peel). Esc closes modals and restores focus.
- Touch targets ≥44 px; inputs 16 px (no iOS zoom); `100dvh` and safe-area insets.
- No information only in a canvas; give canvases an accessible fallback.
- Streaming text: announce finished messages (`aria-live="polite"`), not every token.
