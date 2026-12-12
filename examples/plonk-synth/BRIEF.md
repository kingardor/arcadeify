# Circle It! — Plonk as the toy everyone circled in the mail-order catalogue

> SMALL HOURS MAIL ORDER · LAUNCH ISSUE · PLONK, THE POCKET SYNTHESIZER · FOR iPHONE & iPAD · £6.99 · NO SUBSCRIPTION · BATTERIES NOT INCLUDED (IT'S AN APP)

## Concept
The launch page is the launch issue of a 90s mail-order toy catalogue, and Plonk is the toy on
the cover. Every section is a page of that catalogue: the cover shot of the toy on a studio
sweep with price flashes stuck on, a product spread with lettered callouts pointing at the
parts, a "TRY ME!" demo panel, a staff-pick page from the workshop, and a cut-out order
coupon at the back. The visitor holds a felt-tip: they circle the features they want, the
way every kid circled the catalogue in the weeks before a birthday, and the circles fill in
the order form at the back.

Why it's them: Plonk is literally a toy-sized instrument (a pocket synthesizer) whose
best review is "Absurdly fun"; it came out of a weekend game jam, so its origin is play,
not a product roadmap; it is made by three people, which is the scale of a small toy maker
rather than a platform; and it is sold the old-fashioned way, a fixed price (£6.99) paid
once with no subscription, which is exactly what a catalogue order form is. The catalogue
idiom also brags natively and honestly: price flashes, "NEW!", "AS REVIEWED IN", "WHAT'S
IN THE BOX", and its numbers (4, 12, 16, 64) are the real spec.

Originality: genre conventions only (thumb-index tabs, lettered callouts, price flashes,
review rosettes, cut-out coupons). Copy no real catalogue's masthead, colours, layout or
item-code format, and no toy brand's logo or packaging. Copy no franchise's or brand's
logos, characters, fonts, layouts, sound or catchphrases.

## Rejected worlds
| Idea | Why not |
|---|---|
| Dark SaaS hero + floating iPhone mockup + feature grid | Exactly what the user asked not to have; every app launch looks like this. |
| Synthwave neon grid / vaporwave | The default "synth" costume; 80s, not 90s, and says nothing about Plonk. |
| Skeuomorphic hardware rack / Eurorack patch bay | Every synth app's own UI already does it; reads serious and expensive, the opposite of a £6.99 toy. |
| Bento grid of features | Generic and banned; cards in a grid with no idiom. |
| Memphis-pattern "90s" wallpaper | Decorates with 90s shapes but gives no section a native idiom. |
| 8-bit / handheld LCD game (a Tiger-style electronic game) | Pixel/segment nostalgia is banned, the handheld shape is a specific brand lookalike, and Plonk is an instrument, not a game, even if it came out of a jam. |
| Toy in its box on a shop shelf with a "TRY ME" button | The strongest single image, but it is Mint in Box again (blister, packaging copy) and the box hides the toy, when the whole pitch is that you play it. Its "TRY ME" survives as one page. |
| Kids' TV advert break ("as seen on TV") | The idiom is video: it needs footage and voice-over, and its native copy ("kids love it!") would invent testimonials. |
| Toy-shop demo kiosk | Great hero (press the button), but price, origin and contact have no native place in it. |
| Instruction booklet + warranty card | A manual is a reading surface: it explains rather than brags. The warranty card's shape survives as the order coupon. |
| Christmas wish list to Santa | Charming, but the launch is 14 February, and a list alone has no product pages. Its gesture, circling what you want, becomes the signature interaction here. |

Survivor: **Circle It!**, the mail-order catalogue. Every section has a page it already
owns, the felt-tip circle is an interaction nobody has seen on a launch page, and the
order coupon turns contact into the catalogue's own ending.

## Art direction
- Palette (with roles):
  - desk `#120F16`: the near-black table the catalogue lies on; only in the gutters between pages and the back cover.
  - paper `#F7F1E3`: the catalogue's gloss paper; every reading surface.
  - ink `#16121B`: print black for type, keylines and hard flash shadows.
  - flash yellow `#FFD21F`: price flashes, starbursts, and the focus ring on dark or coloured grounds (ink text on it). On paper and on the toy's plastic the focus ring is ink, because yellow on cream is about 1.3:1.
  - felt-tip red `#E3122F`: only marks the visitor makes (circles, ticks, "want!" scribbles, the wish list), never printed copy.
  - toy plastic tangerine `#FF7417`: the Plonk body, translucent, wherever the toy appears.
  - pads red `#F2283C`, yellow `#FFD21F`, blue `#2F6BFF`, green `#1FBF5B`: only on the toy's four pads and the matching sequencer rows (one per oscillator).
  - page tabs, one per page, set once on the section: cover grape `#5A2FD6`, spread lime `#B4EE2E`, try-me teal `#12B5A5`, workshop pink `#FF4F9E`, order blue `#2F6BFF`. A tab colour appears in that page's thumb tab, folio chip and photo sweep, nowhere else.
- Type (system stacks only, no downloads): display Avenir Next Condensed Heavy italic, caps, tight, for headlines, numbers and flashes (fallback Futura, Arial Narrow, Impact); toy logo Arial Rounded MT Bold, huge, yellow with a thick ink outline and an ink extrusion; marker Marker Felt (fallback Segoe Print, cursive) for the visitor's felt-tip only; mono ui-monospace / SF Mono / Menlo for prices, specs, fine print and the order form's dotted leaders.
- Material/print layer: halftone dots on the photo sweeps, crop marks at page corners, CMYK patches and a barcode in the fine print, a folio strip on every page, a hard flash shadow under the toy, a gloss highlight on the translucent plastic showing the circuit board inside, dashed cut lines with a scissor mark.
- Geometry rule: the printed catalogue is square (grids, folios, coupon, spec tables). Only things stuck on or held by hand tilt, between −8° and +6°: price flashes, rosettes, gift tag, the toy on its sweep, and the coupon once it is snipped free.
- Shapes: starburst price flashes, scalloped review rosettes, a string-hung gift tag, lettered callout bubbles with leader lines, thumb-index tabs, a perforated coupon.

## Sections and idioms (scroll order)
| id | section | idiom |
|---|---|---|
| `pk-cover` | Hero | Catalogue cover: the toy on a grape sweep, playable; £6.99 price flash, "Absurdly fun" rosette, "OUT 14 FEB 2027" gift tag |
| `pk-spread` | Features | Product spread "EVERYTHING IN THE BOX*" (*there is no box): six lettered callouts with leader lines to the toy's parts; circle what you want |
| `pk-tryme` | Demo | "TRY ME!" panel: a 4 × 16 step pad (one row per oscillator, sixteen steps) that plays on request |
| `pk-workshop` | Origin + press | Staff-pick page "FROM THE WORKSHOP": born in a weekend game jam, made by three people, the review rosette, the No-Subscription Promise certificate |
| `pk-order` | Price + launch + contact | Cut-out order coupon: wish list filled from the circles, price table, launch date, SNIP & POST composes a mailto |
| `pk-back` | Footer | Back cover: barcode, fine print, the address |
| (fixed) | Navigation | Thumb-index tabs on the page edge, one per page; the current page's tab pokes out |

## Signature components (all required)
1. **Playable cover toy.** The Plonk device drawn in CSS: translucent tangerine shell with the circuit board showing through, an LCD, a speaker grille, a knob, sixteen step LEDs and four chunky pads (OSC 1–4). Pads depress (80 ms down, spring back) and the LCD answers "OSC 3 · PLONK!". Sound is off until the visitor flips the toy slide switch (SOUND OFF/ON, a real switch with `role="switch"`); with sound off the LCD says "SOUND OFF · FLIP THE SWITCH". Keyboard: pads are buttons; 1–4 keys also hit them while the cover is on screen.
2. **Thumb-index tabs.** Fixed tabs on the right edge (a bottom row on phones), each in its page's tab colour; the tab for the page on screen slides out. Links with visible focus; an IntersectionObserver (no scroll listeners) marks the active one.
3. **Lettered callout spread.** A–F bubbles beside the toy, each wired to its part by a leader line computed from the marker on the (tilted) toy; hovering or focusing a callout thickens its line and lights the marker. Feeds: 4 oscillators, 12 built-in effects, 16-step sequencer, 64 factory presets, MIDI and Bluetooth MIDI, export to WAV. On phones the lines drop and the letters stay on the toy.
4. **Circle It! (felt-tip).** Each callout is a toggle (`aria-pressed`): click or Enter draws a wobbly hand-drawn marker loop around the number (stroke draw, 450 ms), adds a red "want!" scribble and adds the feature to the wish list; again rubs it out. Persists in localStorage. A tally reads "CIRCLED 3 OF 6". Reduced motion: the circle appears whole.
5. **Stuck-on flashes.** Price starburst "£6.99 · PAY ONCE · NO SUBSCRIPTION", the "Absurdly fun" rosette and the gift tag stamp on once (scale 1.25 → 1, rotation settles, 220 ms) when their page first enters; never loop.
6. **TRY ME! step pad.** A big tangerine slab with four coloured rows (OSC 1–4) × sixteen steps, grouped in fours, with a roving-tabindex grid (arrows move, Space/Enter toggles). PLAY runs a playhead along the LEDs; it sounds only if SOUND is on (otherwise the LCD says so) and it stops when the page leaves the screen or the tab is hidden. CLEAR and SHAKE (randomise). Labelled honestly as a toy demo built for this page, not the app.
7. **Staff-pick page.** "IT STARTED AS A WEEKEND GAME JAM" editorial, an "INSPECTED BY ALL 3 OF US" QC sticker, the large review rosette, and the No-Subscription Promise certificate ("Pay £6.99 once. No subscription. That's the deal.") signed Small Hours.
8. **Cut-out order coupon.** Name field (16 px), I'M ON: iPhone / iPad tick boxes (ticked in felt-tip red), MY WISH LIST written in marker from the circled features (or "nothing circled yet" with a link back), a dotted-leader price table (Plonk £6.99 · Subscription none · Postage none, it's an app · Total £6.99), "Available from 14 February 2027". SNIP & POST runs a scissor along the dashed edge (900 ms), the coupon comes loose (tilts −2°, drops 6 px), then the mailto to hi@smallhours.example opens with the wish list in the body. It is a real `mailto:` link, so it works with no JS; reduced motion skips the scissor.
9. **Print furniture.** Folio strip per page, crop marks, CMYK patches, a generated barcode with no digits, absurd fine print ("WARNING: contains small sounds. Not suitable for quiet carriages.").

## Motion grammar
Toy-like and tactile, never floaty. Buttons press: 80 ms down (translateY + shadow collapse), spring back with overshoot (`cubic-bezier(.34,1.56,.64,1)`, 220 ms). Stuck-on things stamp: scale 1.25 → 1 with rotation settling 3° in 220 ms, once per page. Felt-tip draws: stroke-dashoffset 450 ms ease-out, overshooting its own start like a real loop. Scissors travel 900 ms, linear, then the coupon drops loose with a spring. The only repeating motion is the sequencer playhead, which runs only after PLAY, only on screen, only in a visible tab. Reading text never moves, tilts or animates. One event per state change: a circle draws, or a flash stamps, never both at once. Reduced motion: every flash, circle and tab is already in place; the playhead steps without transitions.

## Don'ts
- No real catalogue's masthead, red-and-blue livery or item-number format; no toy brand's logo or multicolour-letter wordmark.
- No 8-bit pixel art, no LCD-handheld game lookalike, no synthwave grid, no neon.
- Invent no facts: no preset names, effect names, BPM, ratings, user counts or extra review quotes. The only numbers are 4, 12, 16, 64, £6.99, 3 and 14 February 2027. No subscription means no "free trial", no tiers.
- Felt-tip red is the visitor's alone; printed copy never uses it.
- No yellow body text, no white text on lime or yellow; text over the photo sweeps sits on paper plates.
- No sound before a gesture; no autoplay; no endless loops; no blend modes; no emoji.
- Never hide the toy under flashes: flashes overlap only its corners.
