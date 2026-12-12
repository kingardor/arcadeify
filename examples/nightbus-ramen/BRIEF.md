# N18 — the last bus home serves broth

> ROUTE N18 · NIGHTBUS RAMEN · LEEDS · THU–SUN 18:00–02:00 · 18 SEATS · NO BOOKINGS · HOLD TIGHT

## Concept
The site is a night bus pulling in at your stop. The hero is the front of the bus with a
real roller destination blind you can wind; the opening hours are the timetable in the stop's
case with a live departure board above it; the menu is a fare chart with a ticket machine
that prints your order as a bus ticket; Jun is on a driver's ID badge with seven service
stripes; the 18-hour broth is the slowest service it runs, drawn as a line diagram the bus
drives along as you scroll; the 18 seats are a deck plan; contact is the request-stop bell.
A fixed "NEXT STOP" display names the section coming up, exactly like the one over a bus
aisle.

Why it's them: the restaurant is called Nightbus. The owner, Jun, drove night buses for
seven years before opening it, and he still runs a night service: 18:00 to 02:00, Thursday
to Sunday, the hours of the last buses home. A night bus takes no reservations either: you
turn up and get on, which is exactly the walk-ins-only rule. The route number N18 is built
from the two 18s the bar already has (18 seats, 18-hour broth); it is a badge, not a claim.

Originality: genre conventions only (roller blinds, "via" lines, stop flags, timetable
cases, fare stages, ticket machines, request-stop bells, moquette). Copy no transit
operator's roundel, logo, livery, typeface, moquette design or map style; the moquette is
an original pattern and the route diagram is not modelled on any real network map.

## Rejected worlds
| Idea | Why not |
|---|---|
| Dark wood, rising steam, one hero bowl photo | The brief's own complaint: every ramen site already is this. |
| Neon Tokyo alley / rain-soaked cyberpunk | The default "Asian food at night" cliché, borrowed scenery; Nightbus is in Leeds and nothing about Jun says Shinjuku. |
| Ticket vending machine (shokken-ki) ordering | Real ramen culture, but it belongs to every ramen bar, not this one, and an order machine implies ordering ahead, which a walk-in-only bar doesn't do. Kept one echo: the fare-machine ticket. |
| Anime / manga ramen shop | Orientalist shorthand, and visually next door to Versus (fighting game, manga ink); the skill's examples are not to be reused. |
| Late-night club flyer / rave poster | True to the hours (till 2am at weekends) but only the hero and the hours have an idiom; menu, Jun and the seats would be decoration. |
| Broth laboratory (18 hours as an experiment log) | Brags about one fact only; every other section would be generic, and it would need invented process steps we don't have. |
| 24-hour greasy-spoon diner | Wrong food, wrong hours (they close at 2), and it reads as American retro. |
| Collectible box / fighting game | Those are Mint in Box and Versus; this example exists to show the method reaching past them. |
| Runner-up: driver's logbook / tachograph | True (Jun's seven years) but it's one section's idea; folded into the bus as the driver's badge. |

## Art direction
- Palette (with roles), as `--nb-*`:
  - ground `#0A0B10`, night tarmac: page background, bus body.
  - panel `#15171F`: machine bodies, timetable case.
  - paper `#F3EEE2`, ticket/timetable stock: anything printed, with ink `#121318`.
  - blind white `#F7F5EE` on blind black `#050506`: the destination blind and section names only.
  - LED amber `#FFB21A`: only things that light up or that you grab in the dark (departure
    board, "NEXT STOP" display, grab-pole, focus ring, the bus marker). Nothing amber is
    decoration.
  - stop red `#C8161D`: only "STOP", the bell and "NOT IN SERVICE". White text on it (5.8:1).
  - moquette teal `#127C77`, magenta `#C2307A`, mustard `#E7A833` on aubergine `#1B1426`:
    fabric only (seat panels, the livery band, the deck-plan seats). Never on text.
  - sodium light `rgba(255,140,40,…)`: the streetlight wash, never a fill.
- Type (system stacks, no downloads in this demo; a production build self-hosts a
  condensed grotesk with an open licence):
  - display: DIN Condensed / Avenir Next Condensed Heavy / Roboto Condensed / Arial Narrow,
    700–900, all caps, for the blind, section names, prices, slams.
  - accent: Marker Felt / Bradley Hand / Segoe Print, for biro notes on paper only (Jun's
    badge, the ticket's "no returns"), at most once per section.
  - mono: SF Mono / Menlo / Consolas / Roboto Mono for times, fares, seat numbers, ticket
    text, the LED board.
  - body copy (paragraphs only): Avenir Next / Segoe UI / Roboto, never below 16 px.
- Material layer: the roller blind's fabric (fine horizontal weave, darkened curl top and
  bottom), an original geometric moquette (quarter circles and bars), thermal ticket paper
  with perforations and a torn edge, LED dot mask on lit text, scratched perspex over the
  timetable, the sodium streetlight wash. All CSS/SVG.
- Geometry rule: everything is level, like a bus panel, with the rounded corners of a bus
  window (radius 18 px, the house number). Only paper (tickets, the timetable sheet) is ever
  off true, at ±3°, as if pinned or torn by hand.
- Shapes: blind boxes, "via" rails, stop flags on poles, ticket stubs with tear lines, rivet
  rows, the request-stop button, route lines with stop ticks.

## Sections and idioms (scroll order)
| id | section | idiom |
|---|---|---|
| `nb-hero` | Hero | Front of the night bus: roller destination blind "NIGHTBUS RAMEN", "via" line of the four bowls, headline on the windscreen, stop flag with the hours |
| `nb-timetable` | Hours, walk-ins | Stop timetable case + live departure board ("DUE" / "NEXT SERVICE THU 18:00") |
| `nb-fares` | Menu and prices | Fare chart (stages 1–4 are the bowls, add-ons are sides) + ticket machine that prints your order |
| `nb-advert` | Press | Bus-side advert panel: listed in The Guide, Best new openings 2026 |
| `nb-driver` | Jun's story | Driver ID badge, seven service stripes, "REASSIGNED: KITCHEN" stamp |
| `nb-route` | 18-hour broth | Line diagram, 18 hourly stops to the terminus YOUR BOWL; the bus drives it as you scroll |
| `nb-seats` | 18 seats | Deck plan in moquette, "0 RESERVABLE" |
| `nb-stop` | Contact | Request-stop bell, "BUS STOPPING" sign, email + Instagram as "alight here" |

## Signature components (all required)
1. **Roller destination blind.** A strip of blind frames (NOT IN SERVICE, DEPOT, LEEDS,
   then NIGHTBUS RAMEN) rolls once on load and lands with a small mechanical overshoot. A
   crank button (and ↑/↓ on the focused blind) winds it through real facts: TONKOTSU £13,
   18-HOUR BROTH, WALK-INS ONLY, LAST BUS 02:00. Reduced motion: it shows NIGHTBUS RAMEN
   at once and the crank cuts between frames.
2. **NEXT STOP display.** Fixed, top: LED text "NEXT STOP: FARE STAGES" naming the section
   coming up, updated by one IntersectionObserver. The only fixed layer that changes.
3. **Live departure board.** Computes open/closed from the visitor's clock in
   Europe/London using only the published hours (after-midnight trading counts as the
   previous day's service): "N18 · NOW BOARDING · LAST BUS IN 1 H 12 MIN" or "NEXT SERVICE
   THU 18:00 · IN 2 D 4 H". Ticks once a second only while on screen and the tab is visible.
   Today's column in the paper timetable is marked; Mon–Wed are hatched NOT IN SERVICE.
4. **Ticket machine.** Fare chart rows have − / + buttons (bowls and sides, real prices).
   ISSUE prints a thermal ticket line by line from the machine's slot: items, total, issue
   time, "WALK-IN ONLY · NOT A RESERVATION". TEAR rips it off (the stub drops at 3°). It is
   a way to add up a round, not an order: copy says so. Keyboard and screen-reader complete
   (`aria-live` announces the total).
5. **Bus-side advert.** A long riveted panel along the bus flank: "AS LISTED IN THE GUIDE ·
   BEST NEW OPENINGS 2026". No invented quote, no star rating.
6. **Driver badge.** Laminated ID: DRIVER JUN, NIGHT SERVICE, seven sleeve stripes for
   seven years. When it comes on screen a red "REASSIGNED: KITCHEN" stamp slams once.
7. **The 18-hour route.** A line diagram of 18 hourly stops ending at the terminus YOUR
   BOWL; a bus marker drives along it from the one scroll rAF. Stops are only hours (HR 01…
   HR 18): no invented recipe steps. Reduced motion: the bus waits at the terminus.
8. **Deck plan.** 18 moquette seats; focus or hover a seat and the LED reads "SEAT 07 ·
   FIRST COME, FIRST SLURPED". Captioned "Not the floor plan. The real number."
9. **Request-stop bell.** A big red push button: press it (or Enter/Space) and the "BUS
   STOPPING" sign lights, the page brakes (translate-only lurch, 250 ms), a short bell rings
   via WebAudio (only on that press), and the email plate lights as "ALIGHT HERE". Focus
   stays on the bell. Contact details are always visible; the bell just makes stopping
   feel like stopping.

## Motion grammar
Mechanical and municipal. Blinds roll with a linear wind and a 6 % overshoot settle
(700–900 ms). Doors open: section reveals split from the middle (`clip-path` inset from
50 % out, 380 ms, once). LEDs snap on and off, never fade. Tickets print in steps
(`steps(8)`, 900 ms) and tear with a 3° drop. Braking is a translate-only lurch, 6 px
decaying over 250 ms, only on the bell. The stamp slams 1.6 → 1 with a 70 ms hold. One
event per state change. Nothing loops: the board ticks once a second only while visible;
the bus marker moves only when you scroll. Reading text (descriptions, Jun's story, the
fare chart) never moves, skews or flickers. Reduced motion: every end state, no rolls,
no prints, no lurch.

## Don'ts
- No real operator's roundel, livery, moquette, typeface or map style; no "Mind the gap"
  style catchphrases.
- No steam, no chopsticks, no wood grain, no red lanterns, no katakana as decoration.
- No pixel-art LED gimmick: the dot mask sits on real text and stays legible.
- Don't invent dishes' ingredients, an address, a phone number, a quote from The Guide,
  reviews, a ticket price for anything not on the menu, or bus-route history for Jun beyond
  "seven years of night buses".
- Don't imply booking or online ordering: the ticket is a calculator with a joke, and
  says so.
- No amber or red text on moquette; no body text on the sodium wash without a plate.
