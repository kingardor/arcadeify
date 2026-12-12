# Board One — Okafor vs. The Wind

> WHITE: MIRA OKAFOR · 2210 FIDE · BLACK: THE WIND · UNRATED · TIME CONTROL: WEATHER PERMITTING · RESULT: *

## Concept
The page is a live broadcast of one chess game that never ends: Mira Okafor (White) against
the wind (Black). Her career is the game score, her drones are her pieces (a knight that
flies over the gap, a rook that climbs towers, a passed pawn that refuses to be pushed off
its square), her open-source wind simulator is the engine that reads Black's play, her
numbers sit in the tournament crosstable, and contact is the chess clock: her clock is
stopped, yours is running.

Why it's them: Mira has played competitive chess since she was 9 and reached 2210 FIDE, and
her whole working life is a game against one opponent. She spent 4 years as a controls
engineer at a turbine maker, then founded Kestrel Lab to fly inspection drones at wind
farms; every project is a move against the wind (Kestrel S reads blades, Kestrel L climbs
towers, Hover-9 holds position in 60 km/h gusts, Gustmap simulates the wind field). The
chess idiom is how she already thinks, and annotation is bragging by design (`!!`, `N` for
novelty, `+−` for "White is winning").

Originality: genre conventions only (printed diagrams with hatched dark squares, scoresheets,
annotation glyphs, the evaluation bar, the clock). Copy no chess site's, federation's or
broadcaster's logos, colours, piece sets, layouts or catchphrases. The pieces are drawn for
this page: plain geometric silhouettes with drone rotor arms.

## Rejected worlds
| Idea | Why not |
|---|---|
| Drone FPV goggles / OSD HUD | Every drone startup's landing page already wears it; it is cyberpunk HUD with a battery icon, and none of it brags. |
| Pre-flight checklist / cockpit | True to flight, but reads as a SaaS dashboard; a checklist has no way to say "this was brilliant". |
| Turbine inspection report (her product's output) | The truest to her work and the dullest: an enterprise PDF with defect boxes. Keep its spirit (annotation) and give it to chess. |
| Met office storm warning / Beaufort scale | All wind, no Mira: the chess, the career and the people vanish, and the weatherman is not her. |
| Field guide to hovering birds (Kestrel Lab's namesake) | The runner-up: species plates for each drone and range maps are lovely, but field guides are modest by nature and her 2210 rating would have nowhere to live. |
| Versus (fighting game) | It's the example, not her: she is a chess player, and a turn-based thinker in a button-mashing world reads as a costume. |
| Mint in Box (collectible toys) | Shrinks industrial drones that climb wind turbines into toys; the scale is the brag and the box throws it away. |
| Bento grid / terminal / neo-brutalism / glassmorphism | Generic portfolio styles; none of them knows who she is. |

## Art direction
- Palette (with roles), prefixed `--kw-`:
  - ground `#0A0C0C` (the hall at night) and plate `#131717` for panels;
  - paper `#EEE9DD`: light squares, scoresheets, the White player plate, body text on dark;
  - ink `#0A0C0C`: text on paper, piece outlines, the hatching on dark squares;
  - **White's ink, hi-vis lime `#D4FF1F`**: only Mira's play (her brilliancies, legal-move
    dots, the White side of the eval bar, focus rings). Never text on paper.
  - **Black's ink, gust orange `#FF5A26`**: only the wind (streamlines, Black's moves, `?`
    marks, the opponent plate). Never text on paper (2.7:1); on the ground only.
  - The two inks never touch each other; paper and ink carry everything else.
- Type (system stacks, no downloads): display **Avenir Next Condensed Heavy** (fallbacks
  DIN Condensed, Bahnschrift Condensed, Arial Narrow, Impact) in caps for names, section
  titles, piece names; accent **Iowan Old Style / Palatino italic** for the annotator's
  commentary only (the chess-book voice), sparingly; mono **ui-monospace / SF Mono / Menlo**
  for notation, coordinates, every number and stat.
- Material/print layer: the printed chess diagram. Dark squares are diagonal hatching, not
  fills; diagrams carry rank and file coordinates and a caption ("DIAGRAM 1 · WHITE HOLDS");
  scoresheets are ruled forms with printed headings; a static paper grain and crop marks on
  paper plates.
- Geometry rule: **everything sits square on the grid (it's a board); the wind is the only
  curve and the only diagonal.** No rotated cards, no skew. Streamlines, gust arrows and the
  hatching are the only things off-axis.
- Shapes: hard rectangular plates with a 4–6 px offset shadow in a player's ink, annotation
  glyphs set huge as stamps, the eval bar, clock windows with a plunger.

## Sections and idioms (scroll order)
| id | section | idiom |
|---|---|---|
| `kw-hero` | Hero | The broadcast title: White and Black player plates, the live diagram with her three drones as pieces and the wind's streamlines across it |
| `kw-score` | Career | The game score: a printed scoresheet, one move per career step, annotated; Black's column is the wind's reply; result `*` (game in progress) |
| `kw-pieces` | Projects | The pieces: pick a piece, see its legal moves on the board and its profile; Gustmap is the engine, which draws the wind field over every square |
| `kw-cross` | Numbers, talks, writing | The crosstable: a ruled results table of every real number she has |
| `kw-clock` | Contact | The chess clock: her side stopped, yours running; choose an offer and press your clock to send the move |
| HUD (fixed) | Progress | The evaluation bar: lime (White) grows with the page, labelled `=` → `⩲` → `±` → `+−` |

## Signature components (all required)
1. **Live diagram with a gust field.** A printed 8×8 diagram (hatched dark squares,
   coordinates) holds Kestrel S as a knight on f3, Kestrel L as a rook on b1 and Hover-9 as
   a passed pawn on e7. Orange streamlines cross the whole hero. Moving the pointer (or
   tapping) blows a gust: the lines bow away from it, the knight and rook are nudged and
   spring back, and the pawn does not move a pixel, while its `HOLDS` tag lights. One finite
   gust sweeps across on load. The loop sleeps as soon as the lines settle. Reduced motion:
   the lines are drawn once, still.
2. **Game score with replay.** Eight moves on a scoresheet, built from the facts (first
   competitive board at 9; 4 years as a controls engineer at a turbine maker; founding
   Kestrel Lab; each drone; Gustmap; talks and posts). Click a move, or use ←/→, Home/End
   and the |◂ ◂ ▸ ▸| buttons: the move is marked, its annotation glyph stamps in huge and the
   annotator's comment appears. The annotator admits "moves 4–8 may transpose": their order
   is narrative, not dated.
3. **Pieces with legal moves.** A piece list (tab buttons) beside a board. Selecting a piece
   lights its legal squares in lime (the knight's hops, the rook's whole file: it climbs
   towers, the pawn: one ringed square that it holds, plus its promotion square marked
   "PENDING") and fills the profile plate with only real facts. Selecting Gustmap (the
   engine) draws a gust arrow on every square: the board becomes a wind field.
4. **Evaluation bar HUD.** A fixed bar on the left edge; White's lime share grows with page
   progress and its glyph moves `=` → `⩲` → `±` → `+−`. A HUD label names the current
   phase. Updated by the single scroll rAF, written only when changed.
5. **Crosstable.** One ruled, square table with every real number (2210, 9, 4, 3, 40 min,
   60 km/h, 1.2k, 2, 5) and a final row for THE WIND: unrated, no pieces, never resigns.
6. **Chess clock contact.** Her window reads `—:—` ("stopped: she has moved"); yours counts
   up only while the clock is on screen and the tab is visible. Pick an offer (offer a draw:
   collaborate; challenge: an inspection job; analyse: Gustmap) and press your plunger: it
   depresses and opens a mailto to hello@kestrel.example with that subject. The address is
   also printed plainly.

## Motion grammar
Chess moves are placed, not thrown: a piece or marker snaps square-to-square in 160–200 ms
with a short settle; annotation glyphs stamp in (scale 1.35 → 1 in 140 ms, no bounce);
plunger presses are 80 ms down. The wind is the only fluid thing on the page: streamlines
ease on a damped spring and come to rest within about a second; nothing loops. The clock
ticks only in view. Reading text (annotations, profiles, the table) never moves. Reduced
motion: no sweep, no gusts, no stamps; every state is still and complete.

## Don'ts
- No real chess site, federation or broadcaster lookalikes (no green-and-cream boards, no
  famous piece sets, no "brilliant" badge copies). Hatched print diagrams only.
- No Unicode chess glyphs as icons (some render as emoji); pieces are SVG.
- Never orange or lime text on paper; never lime and orange touching.
- No invented numbers: no evaluation scores, no dates, no talk or post titles, no rating
  history. The eval bar is qualitative glyphs only.
- No endless wind: the field rests when you stop.
- Don't make it a cockpit or a drone HUD; the drones live inside the chess world.
