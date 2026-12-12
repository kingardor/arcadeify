---
name: arcadeify
description: Arcadeify a website — rebuild a portfolio, personal site, product page, launch microsite or chat UI as one loud, fully committed world (a fighting game's menus, a collectible toy in its box, and so on) where every section becomes a native piece of that world, in the style of akashjames.com's two designs, Versus (manga-ink fighting game) and Mint in Box (premium collector packaging). Use this whenever someone wants a site that is bold, themed, experimental, off-beat, "not generic", playful, game-like, toy-like or heavily animated, asks to arcadeify or gamify a page, asks for something "like akashjames.com", "like Versus" or "like Mint in Box", or wants to restyle an existing site into a theme, even if they never say "arcade".
---

# Arcadeify

An arcadeified site does not wear a theme as decoration. It picks one world the subject
genuinely belongs to and lets that world's own UI carry the content: a career becomes an
arcade ladder, skills become a move list with frame data, projects become boxed
collectibles on a pegboard, contact becomes a shipping label. Visitors understand each
section instantly because they already know the idiom, and the idiom does the bragging.
"Arcade" is the attitude, not a limit: the world can be a fighting game, a toy aisle, or
anything else the subject truly belongs to.

Two finished examples define the bar. Read the one closest to the request before you design:

- `references/versus.md` — **Versus**: the site as a fighting game, printed like a riso/manga
  fight poster. Black, white and one spot ink per chapter; ultra-condensed slams; −12°
  diagonals; misregistered overprints; halftone; hit-stop motion.
- `references/mint.md` — **Mint in Box**: the subject as a limited-edition collectible.
  A garage wall at night; premium designer-toy packaging; chrome toy logos; blister
  bubbles with glare; physical, springy, weighty motion.

`examples/` holds three briefs this skill produced for non-tech-portfolio subjects (a
drone engineer who plays chess, a synth app, a ramen bar). Skim one `BRIEF.md` to see the
expected depth, especially the "Rejected worlds" table, but never reuse their worlds.

Always also read `references/craft.md` (rendering, performance and accessibility rules learnt
the hard way on real phones) before writing CSS. `references/brief-template.md` is the
format for the design brief.

## 1. Find the world (don't take your first idea)

The world must be *true to the subject*, not just fun. Versus works because its subject, Akash James, is a gamer
whose robots have real attitude and whose career has literal rounds and an acquisition
"finisher". Mint works because he founded a diecast collectibles store and builds
palm-sized machines. Write that justification down ("Why it's them") — if you can't, the
world is wrong.

Then critique yourself before proposing:

1. List the obvious options (cyberpunk HUD, OS desktop, terminal, bento grid,
   neo-brutalism, ember-on-black with grain, synthwave, glassmorphism). Say in one line why
   each is generic, and drop it.
2. Mine the subject's real life — hobbies, things they built or collected, the shape of their
   career, the voice of their products — for 4–6 candidate worlds.
3. For each, test: does *every* section have a native idiom? Does the idiom naturally brag
   (stats, ratings, "NEW!", "LIMITED")? Can it hold real numbers honestly? Is there one
   signature interaction nobody has seen on a portfolio?
4. Propose 2–3 survivors, each with its concept line, "why it's them", the section map
   and the signature interactions. Show the rejected ideas with reasons. Let the user pick
   unless they already chose.

Copy genre *conventions* only (character select, VS screen, blister packs, starbursts,
certificates). Never copy a franchise's or brand's logos, characters, fonts, layouts,
catchphrases or package shapes — and don't build a recreation of a specific existing game or
product.

## 2. Map every section to a native idiom

Every content section gets a thing the world already has. Write it as a table with section
ids in scroll order. The two examples:

| Content | Versus (fighting game) | Mint in Box (collectible) |
|---|---|---|
| Hero | Title screen, name slam, "PRESS START" | Mega blister pack that opens on scroll |
| Current job | Boss stage, the product suite as ultimate moves | Platinum Edition box set, "6 FIGURES INCLUDED" |
| Career | Arcade ladder, newest first, "STAGE 4 · CLEARED" | Graded slab + certificate of provenance |
| Skills | Move list with input notation and frame data | Accessories sold separately |
| Projects | Character select → VS screen → stage | Pegboard of boxes: flip, tear open, tray |
| Talks | Replay theatre with REC badge | As seen on TV |
| Writing | Lore codex, "LORE #07" | Instruction manuals, "MANUAL No. 07" |
| Honours | Trophy room with rarity tiers, "9/9 · 100%" | Lit trophy shelf, foil stickers |
| Contact | CONTINUE? countdown, 3-letter initials | Shipping label that composes a mailto |
| An AI assistant | Player 2 waiting, "2P · READY" | Talking figure box No.03, "ONLINE" |
| Easter egg | Locked "?" boss slot | Chase variant after opening all 8 |

A strong map turns real internals into the idiom (the chat's thinking time becomes a super
meter; words streamed become a combo counter) so the theme carries meaning instead of
decorating it.

## 3. Write the brief, then build

Fill `references/brief-template.md` before coding: concept line, why it's them, art direction
(palette with roles, a type trio, shapes), the section/idiom table, 6–11 numbered
**signature components** with concrete behaviour, a **motion grammar** paragraph, and
**don'ts**. The brief is what keeps the build from drifting into generic cards.

The art-direction kit both examples share:

- **Palette with roles, not a swatch dump.** A near-black ground, a warm paper white, and
  very few loud inks with named jobs (Versus: one spot per chapter; Mint: two neon spills +
  one per-object packaging pair). Define them as prefixed custom properties.
- **Type trio.** A display face with character used huge (Big Shoulders 900 condensed caps;
  Mona Sans italic at 125% width), an accent face used sparingly (Permanent Marker for
  taunts; Bungee for bursts), and JetBrains Mono for every number, stat, spec and timer.
  Self-host all fonts (woff2, open licence).
- **A print/material layer.** Something that makes the screen feel made: halftone dots and
  misregistration (Versus), noise, crop marks, CMYK squares, barcodes, euro holes (Mint).
  Draw these in CSS/SVG, never stock clip-art.
- **One geometry rule.** Versus tilts on −12° and keeps only data tables square; Mint tilts
  objects a few degrees off true, like things hung by hand.

## 4. Content and voice

- Microcopy (section names, labels, jokes, warnings) is yours and should be loud: sassy,
  braggy, a bit unhinged. One great line beats five okay ones. Match the subject's spelling
  conventions (British, in the examples).
- **Facts are not yours.** Every number, client, date, quote and claim comes from a source
  (the content module, LinkedIn, READMEs). Stats blocks are derived honestly from real facts
  ("TESTS 883", "LATENCY 0.67 s"); a missing number stays missing. Never invent.
- Keep all content in one data module; sections only reshape it.
- Private or closed-source work: screenshots are fine, but never link or quote a repo the
  owner hasn't made public.

## 5. Motion

Each world has its own grammar; write it down and keep to it.

- Versus: slams with overshoot, hit-stop (freeze 60–80 ms on impact), translate-only screen
  shake that decays in ~300 ms, one-frame flashes, diagonal clip-path wipes, halftone
  dissolves, speed lines. Loud but timed.
- Mint: physical — springs with overshoot, damped pendulum sway on scroll velocity, 3D card
  flips in perspective (~600 ms), glare sweeps that follow the cursor, jagged clip-path
  tears, sticker peel with curl and shadow. Everything has weight; nothing floats.

One big event per state change: never fire a cut-in, a meter and a counter at full volume
together. Reading surfaces (body copy, chat answers) sit on a flat, unskewed, unanimated
plane; skew, halftone and bursts belong to the chrome. Reduced motion gets a still,
complete, readable page.

## 6. Build rules

- Prefix every selector, keyframe and custom property (`.vs-`, `.mb-`, …); no global
  element selectors; root `<main class="<prefix>-root">`.
- Animate transform, opacity and clip-path. One rAF for all scroll-driven visuals, writing
  styles to refs only when the value changed — no per-element scroll listeners and no React
  re-render per frame.
- Follow `references/craft.md` (no blend modes on big layers, no endless loops, no
  inherited-colour transitions, lite rendering for phones and GPU-less machines).
- Fixed backgrounds stay behind content; text over imagery gets scrims or plates for ≥4.5:1.
- Banned (they read as generic): cards-in-a-grid, bento, glassmorphism, marquee tickers,
  "scroll to explore" mouse icons, pulsing "available" dots, emoji as icons, 8-bit pixel art.

## 7. Verify like a critic

Screenshot with headless Chrome at 1440×900, 768×1024 and 390×844, at several scroll
positions and after each signature interaction; read the screenshots and fix what looks
weak or generic before reporting. Check the console, keyboard focus on every control,
reduced motion, and contrast where text crosses imagery. Report what you built, the
signature interactions, files, screenshot paths and known gaps.
