# Mint in Box — the subject as a limited-edition collectible

Live at [collector.akashjames.com](https://collector.akashjames.com). Source:
[`src/proposals/mint/`](https://github.com/kingardor/kingardor.github.io/tree/main/src/proposals/mint) (`BRIEF.md`, `mint.css`, `box.css`, `sections.css`). When you can, read
those files; the essentials are below.

> AKASH JAMES · AI ARCHITECT ACTION FIGURE · 1:1 SCALE · SERIES 2026 · No. 001/001 · BATTERIES NOT INCLUDED

## Concept
The page is a collector's garage at night. The hero is a giant blister pack with the subject
inside (scroll and it opens: they come out of the box); projects are boxed collectibles on a
pegboard you pick up, flip and tear open; career is a graded slab with a certificate of
provenance; contact is a shipping label. Packaging copy is the perfect braggy format:
starbursts, "NEW!", "INCLUDES", "COLLECT THEM ALL", absurd warnings
("WARNING: contains small agents. Not suitable for clouds.").

Premium designer-toy packaging, never cheap clip-art; no Hot Wheels / Matchbox / Funko /
Mattel lookalikes (no flame logos, no copied blister shapes).

## Palette and setting
```css
.mb-root {
  --mb-void: #0E0C10;   /* charcoal pegboard wall */
  --mb-ink: #121014;
  --mb-bone: #F4F0E8;   /* text */
  --mb-paper: #F3EEE3;  /* printed card */
  --mb-pink: #FF2E88;   /* neon spill, top-right */
  --mb-ember: #FF3D00;  /* neon spill, bottom-left */
  --mb-yellow: #FFD400; /* shelf talkers, focus ring, pills */
  --mb-toy: 'MB Mona', system-ui, sans-serif;     /* Mona Sans variable, wdth 75–125 */
  --mb-sign: 'MB Bungee', Impact, sans-serif;     /* bursts, badges */
  --mb-mono: 'JetBrains Mono', ui-monospace, monospace; /* spec plates, fine print */
  --mb-spring: cubic-bezier(.34, 1.56, .64, 1);
}
```
Pegboard holes every ~28 px with a per-hole inner shadow. Light should feel real (soft
falloff), not flat:
```css
background:
  radial-gradient(60vmax 50vmax at 104% -6%, rgba(255,46,136,.34), rgba(255,46,136,.08) 45%, transparent 70%),
  radial-gradient(60vmax 50vmax at -6% 108%, rgba(255,61,0,.32), rgba(255,61,0,.07) 45%, transparent 70%),
  radial-gradient(120% 90% at 50% 40%, transparent 55%, rgba(5,4,6,.6));
```
(The live site screen-blends this wash on desktop and drops it in lite rendering.)

**Each object gets its own packaging pair**, e.g. black + safety yellow `#FFD400`;
magenta `#FF2BD6` + charcoal; violet `#7A4CFF` + silver; fire orange `#FF6A00` + deep red
`#8A0F0F`; teal `#00A6A6` + white; hot pink + chrome; electric blue `#2C5BFF` + white;
acid green `#9DFF00` + black; the flagship set deep navy `#0B1E4D` + platinum foil.

## Type
- **Mona Sans** variable for toy logos: italic, 900, `font-stretch: 125%`, tight tracking,
  chrome bevel from layered gradients/text-shadows.
- **Bungee** for starbursts, badges, pills.
- **JetBrains Mono** for spec plates and fine print.

## Signature techniques

**Chrome toy logo**:
```css
.mb-chrome {
  position: relative; display: inline-block;
  font: italic 900 1em/0.86 var(--mb-toy); font-stretch: 125%; letter-spacing: -.035em;
  color: transparent; padding: 0 .08em .06em .02em;
  background: linear-gradient(178deg, #fff 0%, #f4f6fa 30%, #9aa3b1 47%, #3c424d 52%, #c9d0da 62%, #fff 78%, #aab2bf 100%);
  -webkit-background-clip: text; background-clip: text;
  -webkit-text-stroke: .012em rgba(20,20,26,.65);
}
.mb-chrome::before {               /* the extruded dark bevel behind */
  content: attr(data-text); position: absolute; inset: 0; z-index: -1; padding: inherit;
  color: #17151b; -webkit-text-stroke: .05em #17151b;
  text-shadow: .02em .02em 0 #17151b, .04em .04em 0 #17151b, .06em .06em 0 #17151b,
               .08em .08em 0 #0a090c, .1em .12em .18em rgba(0,0,0,.55);
}
```
Gold variant: swap the gradient for `#fff6c8 → #ffe066 → #b07d12 → #5a3b05 → #f5c842 → #fff3b0`.

**Blister bubble** with a glare band that moves (cursor or hover):
```css
.mb-blister {
  position: absolute; inset: 0; pointer-events: none; border-radius: inherit;
  background:
    linear-gradient(112deg, transparent 30%, rgba(255,255,255,.32) 37%, rgba(255,255,255,.06) 41%, rgba(255,255,255,.2) 43%, transparent 48%),
    radial-gradient(130% 70% at 50% -10%, rgba(255,255,255,.3), transparent 50%);
  background-size: 260% 100%, 100% 100%;
  background-position: var(--gx, 70%) 0, 0 0;
  box-shadow: inset 0 0 0 .6cqw rgba(255,255,255,.5), inset 2cqw 3cqw 6cqw rgba(255,255,255,.15), inset -3cqw -5cqw 9cqw rgba(0,0,0,.45);
  transition: background-position .6s ease;
}
.mb-box:hover .mb-blister { --gx: 10%; }
```
Size box internals in container units (`cqw`) so a box scales as one printed object.

**Shelf talker** (section sign): a yellow/pink/ember card, `clip-path` with one cut corner,
`rotate(-1.5deg)`, noise overlay, big italic expanded uppercase title, mono kicker.

**Print furniture** (inline SVG, generated): starburst with one real fact, euro hang-hole,
barcode, CMYK squares, crop marks, registration target, batch code, `AGES 25+` badge, fine
print with absurd warnings.

## Components (the full set on the live site)
1. Mega-box hero: a blister window frames the subject (never covers the face); toy logo,
   "ACTION FIGURE", "SERIES 2026 · No. 001/001", burst "NOW WITH VLMs!", side callouts from
   real stats, cursor glare. Sticky ~200vh: the bubble hinges open (rotateX in perspective,
   glare flares), the card drops away — fully reversible with scroll.
2. Flagship box set: a wide premium box, "6 FIGURES INCLUDED", one compartment per product;
   hover lifts one, click shows its facts.
3. Pegboard (projects): boxes hang on pegs at slightly irregular positions/angles and sway as
   damped pendulums on scroll velocity and hover. Click: the box flies to centre (FLIP / View
   Transition) and scales up; flip to the back ("FEATURES!", spec plate, "INCLUDES:", a
   "COLLECT ALL 8" checklist in localStorage); a perforated "TEAR HERE ▸" strip (drag or button)
   spills images into a compartmented tray. Esc puts it back.
4. Chase variant: open all 8 → a gold-foil prototype box holding the archive (plus a "peek"
   link for impatient people).
5. Provenance (career): a graded slab (thick bevelled acrylic, "GEM MINT 10", cert number)
   with a certificate of owners, newest first, expandable; acquisitions as "Changed hands: A → B".
6. Accessories sold separately (skills): small accessory blister cards, hover jiggles.
7. As seen on TV (talks): retro TV-spot cards with event seals; inline playback.
8. Instruction manuals (writing): stacked booklets, publication as publisher, date as print run.
9. Trophy shelf (honours): foil stickers and trophies on a lit glass shelf.
10. Peelable stickers: drag one off a sheet (curl + shadow), drop anywhere, positions persist,
    double-click removes.
11. Shipping label (contact): "SHIP TO: …", fields compose a mailto, "FRAGILE: CONTAINS IDEAS",
    priority stamp, price-gun sticker "PRICELESS — MAKE AN OFFER".

## Chat skin idiom ("talking figure, box No.03, opened flat")
The screen is the assistant's own box unfolded into a printed dieline (fold lines, glue
flaps, crop marks). Empty → box front with a "TRY ME!" arrow and the phrase list printed on
the box; question → "STEP 3 · YOU ASK:" instruction-booklet step; thinking → battery meter
charges, speaker grille glows; tool call → LEGO-style "PARTS NEEDED: 1× PROJECTS PACK";
streaming → "SHE SAYS:" in a flat comic speech bubble; done → "ACCESSORIES INCLUDED" tray
holds the data blocks; stopped → "PULLED THE TAB"; error → "LOW BATTERY" stamp with retry;
input is a "MY QUESTION:" write-in coupon with a round red TRY ME button. Killed ideas:
pull-string drag to send (not keyboard-reachable), fake "allow 4–6 weeks" latency, a
character-limited display, condition grades.

## Motion grammar
Physical. Springs with overshoot (`--mb-spring`), damped pendulum sway, 3D flips in
perspective (~600 ms), glare sweeps, jagged clip-path tears, sticker peel with curl and
shadow. Everything has weight; nothing floats.
