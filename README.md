# arcadeify

A Claude skill that turns a website into one loud, fully committed world. A portfolio becomes
a fighting game. A product page becomes a limited-edition collectible in its box. Every section
becomes something that world already has: the career is an arcade ladder, skills are a move
list with frame data, projects are a character select, contact is a CONTINUE? screen.

It's built from the two designs on [akashjames.com](https://akashjames.com):

- **Versus** ([akashjames.com](https://akashjames.com)): a manga-ink fight poster in motion.
  Black, white and one spot ink per chapter, ultra-condensed slams, −12° diagonals,
  misregistered overprints, halftone, hit-stop.
- **Mint in Box** ([collector.akashjames.com](https://collector.akashjames.com)): the subject
  as a premium designer toy. A garage wall at night, chrome toy logos, blister packs with
  glare, a pegboard of boxes you flip and tear open.

Both sites are open source: [kingardor/kingardor.github.io](https://github.com/kingardor/kingardor.github.io).

## What the skill does

1. **Finds the right world for the subject.** It lists the generic options (terminal,
   bento grid, cyberpunk HUD…), says why each is generic, and proposes worlds that are true
   to the person or product: each one comes with a reason, the section map and its
   signature interactions.
2. **Maps every section to that world**, using the Versus and Mint mappings as worked examples.
3. **Writes a design brief before coding**: palette with roles, three typefaces, signature
   components, motion grammar and don'ts.
4. **Builds it** with techniques taken from the real sites (overprint headlines, skewed plate
   buttons, chrome toy logos, blister glare, slam and hit-stop keyframes).
5. **Follows craft rules learnt on real phones**: no blend modes on big layers, lite
   rendering for weak GPUs, decorative animations that stop instead of looping forever,
   native scrolling, contrast, keyboard use and reduced motion.
6. **Checks its own work** with screenshots at desktop, tablet and phone sizes.

Microcopy is loud. Facts are not invented: every number comes from a source.

## Install

**Claude Code** (all your projects):

```bash
git clone https://github.com/kingardor/arcadeify ~/.claude/skills/arcadeify
```

Or for one project only, clone it into that project's `.claude/skills/arcadeify`.

**Claude apps:** download this repo as a ZIP and upload it where you manage your skills.

## Use

Type `/arcadeify` in Claude Code, or just ask:

> Arcadeify my portfolio. I build drones and I've been a competitive chess player since I was 9.

> Make the launch page for our synth app feel like a toy you'd find in a 90s catalogue, not another SaaS page.

## Files

| File | What's in it |
|---|---|
| `SKILL.md` | The method |
| `references/versus.md` | The fighting-game recipe: tokens, techniques, components, chat skin |
| `references/mint.md` | The collectible recipe: tokens, techniques, components, chat skin |
| `references/craft.md` | Rendering, performance and accessibility rules |
| `references/brief-template.md` | The design brief format |

## Licence

MIT © Akash James. Use it, fork it, make loud websites. The skill copies genre conventions
only, and tells Claude never to copy a franchise's or brand's logos, characters or layouts.
