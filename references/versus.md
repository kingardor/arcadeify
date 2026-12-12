# Versus — the site as a fighting game, printed as a manga fight poster

Live at [akashjames.com](https://akashjames.com). Source: [`src/proposals/versus/`](https://github.com/kingardor/kingardor.github.io/tree/main/src/proposals/versus)
(`BRIEF.md`, `versus.css`, `sections.css`, `select.css`, `data.js`). When you can, read
those files; the essentials are below.

> PLAYER 1: AKASH JAMES · CLASS: AI ARCHITECT · STYLE: VISION + AGENTS · DIFFICULTY: UNFAIR

## Concept
The homepage is a fighting game's menu system. The subject is the playable fighter, their
projects are the roster, career is story mode / an arcade ladder, skills are a move list
with frame data, honours are trophies, contact is the continue screen. Fighting-game UI is
bragging by design: stats, titles, taunts, ratings. Modern fighting-game energy — never
8-bit pixel art, never a franchise reference.

## Palette "Manga Ink"
Black, white and ONE spot colour per chapter. Tokens (scoped to the root):

```css
.vs-root {
  --vs-ink: #0A0A0A;      /* ground, keylines, hard shadows */
  --vs-paper: #F4F1EA;    /* body text, outlines */
  --vs-hi: #FFFFFF;       /* main highlight: HUD bars, headlines, buttons (ink text on it) */
  --vs-spot: #FF2A2A;     /* the chapter's spot: offset shadows, misregistration, tags */
  --vs-p1: #FFFFFF;       /* player 1 (the subject) */
  --vs-boss: #161616;     /* boss / stage ground */
  --vs-blue: #2F6BFF;     /* reserved for ONE special entity (the boss); nothing else is blue */
  --vs-display: 'Big Shoulders Display', Impact, 'Arial Narrow', sans-serif;
  --vs-marker: 'Permanent Marker', cursive;
  --vs-mono: 'JetBrains Mono', ui-monospace, monospace;
  --vs-pad: clamp(18px, 4vw, 64px);
}
```

Chapter inks used: house red `#FF2A2A` on the title and the close, then ember, cyan, cobalt,
red, violet, amber as the acts change. Each **section sets its own `--vs-spot` once**; only
fixed layers (HUD, stage tint, print layer) follow the act on screen. Never set it on
`<html>`/root and transition it — that repaints the whole page (see craft.md). In a roster,
each tile/preview/VS-half sets its own ink locally. Tints: `color-mix(in srgb, var(--vs-spot) 22%, transparent)`.

## Type
- **Big Shoulders Display** 900, ultra-condensed caps for slams, names, buttons, HUD.
- **Permanent Marker** for taunts only, sparingly.
- **JetBrains Mono** for frame data, stats, timers, body labels.

## Signature techniques

**Misregistered overprint** — headline duplicates offset 3–6 px in spot and white:
```css
.vs-mis { position: relative; display: inline-block; isolation: isolate; }
.vs-mis::before, .vs-mis::after {
  content: attr(data-text); position: absolute; inset: 0; padding: inherit;
  z-index: -1; pointer-events: none; white-space: inherit;
}
.vs-mis::before { color: var(--vs-spot); transform: translate(calc(var(--vs-mx, 5px) * -1), var(--vs-my, 3px)); }
.vs-mis::after  { color: var(--vs-hi);   transform: translate(var(--vs-mx, 5px), calc(var(--vs-my, 3px) * -1)); opacity: .92; }
```
`<h1 class="vs-mis" data-text="AKASH JAMES">AKASH JAMES</h1>`

**Skewed plate buttons** with hard offset shadows:
```css
.vs-btn {
  font: 900 1.35rem/1 var(--vs-display); letter-spacing: .04em; text-transform: uppercase;
  padding: .7em 1.4em .6em; color: var(--vs-ink); background: var(--vs-hi);
  transform: skewX(-12deg); box-shadow: 6px 6px 0 var(--vs-ink);
  transition: transform .14s cubic-bezier(.2,.9,.3,1.3), box-shadow .14s;
}
.vs-btn:hover  { transform: skewX(-12deg) translate(-3px,-3px); box-shadow: 9px 9px 0 var(--vs-ink); }
.vs-btn:active { transform: skewX(-12deg) translate(3px,3px);  box-shadow: 2px 2px 0 var(--vs-ink); }
```

**Halftone print layer** over the background (a fixed, pointer-events-none layer):
```css
background:
  radial-gradient(circle, rgba(10,10,10,.5) .85px, transparent 1.3px) 0 0 / 4px 4px,
  radial-gradient(120% 90% at 50% 30%, transparent 55%, rgba(10,10,10,.55) 100%);
```
(The live site multiplies it; in lite rendering drop the blend and lower opacity instead.)

**HUD** — fixed top: P1 tag plate + skewed health bar (`skewX(-24deg)`, segment ticks via
`repeating-linear-gradient`), a clipped timer showing "∞", a super meter that fills with
page progress and is full at contact. Slides in after the title (`translateY(-110%)` → 0).

**Slam keyframes** (overshoot + hit-stop hold):
```css
@keyframes vs-slam {
  0%, 6% { transform: scale(2.2); opacity: 0; }
  16%     { transform: scale(.94); opacity: 1; }
  22%     { transform: scale(.94); }          /* hit-stop */
  30%     { transform: scale(1.02); }
  36%,100%{ transform: scale(1); }
}
@keyframes vs-wipe { from { clip-path: inset(0 100% 0 0); } to { clip-path: inset(0 0 0 0); } }
```
Title name: scale 1.8 → 1, a one-frame white flash, a 6 px translate-only shake decaying
over ~300 ms.

**Cut-ins** — a diagonal strip on each act change, ~1.4 s total (0.15 s wipe in, 1 s read,
0.25 s wipe out) naming that act's "super" ("ARMOUR UP", "RED EYE", "FINAL FORM").
Translucent, never over an open modal.

**Shapes** — chunky parallelogram plates, double outlines, speed lines, SVG impact bursts
and ink splatters drawn as paths; `clip-path: polygon(...)` for angled panels.

## Components (the full set on the live site)
1. Title screen: name slam, class/style/difficulty subtitle, blinking "SCROLL TO START"
   (any key/click/scroll starts), corners "CREDITS 00" (counts clicks) and "1P 2026".
2. Combo meter: scroll velocity → "12 HITS" in the margin with rating words at thresholds
   ("NICE", "BRUTAL", "UNHINGED", "ARCHITECTURAL"); decays when idle; hidden under reduced motion.
3. Arcade ladder (career): newest first; current job as BOSS STAGE, numbered from the bottom
   so the page counts down; oldest roles share "THE ORIGIN" with an "ACQUIRED!" finisher;
   side roles as ASSIST cameo cards.
4. Move list (skills): each skill with SVG input notation (arrows + buttons) and frame-data
   columns from real numbers ("HYPER MEMORY · 73% fewer calls"); hover plays the input.
5. Character select (projects): roster + a locked "?" slot that unlocks after every tile is
   hovered; hover shows big portrait, title, 4-stat block from real facts, taunt bubble;
   Enter → VS screen (diagonal split, "VS" crash, burst, shake) → stage (detail page); Esc back.
6. Replay theatre (talks) with REC badge and inline youtube-nocookie playback.
7. Lore codex (writing): "LORE #07", publication and date.
8. Trophy room (honours): rarity tiers, each "UNLOCKED" as it scrolls in, "TROPHIES 9/9 · 100%".
9. Continue? (contact): "CONTINUE? 9 … 8 …" runs only while in view, ends on
   "GAME OVER? NEVER." (no reset); 3-letter arcade initials personalise the mailto subject.
10. Player 2: an assistant waits bottom right, "2P · VERONICA · READY", in the chapter ink;
    hides on the title, in the last section and while modals are open; tucks away on phones
    while scrolling down.

## Chat skin idiom ("Training Room vs THE QUEEN")
Empty → "HERE COMES A NEW CHALLENGER!" splash; question → skewed `P1 ▸` slab; thinking →
super meter fills; each tool call → a cut-in named after the matching site section;
streaming → win-quote box with a combo counter of words streamed beside it (never on the
text); done → frame-data strip (STARTUP = time to first token, ACTIVE, HITS, MOVES), all
real; stopped → BLOCKED!; error → "CONNECTION K.O. · CONTINUE?" with retry; send is
"FIGHT ▸", stop is "BLOCK ■". Killed ideas: dialogue-box pagination, health bars that drain
per question, idle K.O. countdowns.

## Don'ts
No pixel-art retro; no franchise references; no emoji; never bury the subject's face under
UI; no unreadable text on bright ink (check contrast).
