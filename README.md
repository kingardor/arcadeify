# arcadeify

An agent skill for Claude Code, Codex, Antigravity, Gemini CLI, OpenCode, Cursor and Copilot that turns a website into one loud, fully committed world. A portfolio becomes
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

## Examples

Three subjects, all fictional, each given to the skill as a single prompt. Each folder holds
the brief the skill wrote (with the worlds it rejected and why), a one-file demo page you can
open in a browser, and screenshots.

<table>
  <tr>
    <td width="33%"><a href="examples/drone-chess/"><img src="examples/drone-chess/desktop-hero.png" alt="Mira Okafor vs The Wind: a cream name card and a hatched chessboard with drones drawn as chess pieces, orange wind lines across the page."></a></td>
    <td width="33%"><a href="examples/plonk-synth/"><img src="examples/plonk-synth/desktop-hero.png" alt="Plonk: a 90s mail-order catalogue cover on purple, a chunky yellow PLONK logo, an orange toy synth with four coloured pads and a £6.99 starburst."></a></td>
    <td width="33%"><a href="examples/nightbus-ramen/"><img src="examples/nightbus-ramen/desktop-hero.png" alt="Nightbus Ramen: the front of a night bus with an N18 destination blind, the headline THE LAST BUS HOME IS A BOWL, and a bus-stop sign with the opening hours."></a></td>
  </tr>
  <tr>
    <td valign="top"><b><a href="examples/drone-chess/">Board One</a></b><br><sub>A drone engineer who plays competitive chess. Her portfolio is a live broadcast of one endless game: Okafor vs. The Wind. Her drones are the pieces, her career is the scoresheet, contact is a chess clock.</sub><br><sub><i>"Arcadeify my portfolio. I build inspection drones for wind farms… I've played competitive chess since I was 9."</i></sub></td>
    <td valign="top"><b><a href="examples/plonk-synth/">Circle It!</a></b><br><sub>A £6.99 pocket synth app launched as the cover star of a 90s mail-order toy catalogue. Circle the features you want with a red felt-tip and they fill in the order form you snip off at the back.</sub><br><sub><i>"Make the launch page for our synth app feel like a toy you'd find in a 90s catalogue, not another SaaS page."</i></sub></td>
    <td valign="top"><b><a href="examples/nightbus-ramen/">N18</a></b><br><sub>A ramen bar run by a former night-bus driver becomes the last bus home: a roller destination blind, a live departure board from the opening hours, a fare-stage ticket machine, and a request-stop bell.</sub><br><sub><i>"Our ramen bar needs a website and every ramen site looks the same: dark wood, steam, a bowl photo. Make it loud."</i></sub></td>
  </tr>
</table>

To see one live, download the repo and open `examples/<name>/index.html` in a browser.
Each page is self-contained, with no network requests. They're demos, not finished
production sites: they use system fonts (designed on macOS), and they've only been checked in
headless Chrome, not on real phones.

## Install

arcadeify is a standard [Agent Skill](https://agentskills.io): a folder with a `SKILL.md`
at its root. Any tool that reads skills can use it.

### The quick way: the `skills` CLI

```bash
npx skills add kingardor/arcadeify -g -a claude-code
```

Swap `claude-code` for your tool: `codex`, `antigravity`, `gemini-cli`, `opencode`,
`cursor` or `github-copilot`. Leave out `-g` to install into the current project, or
leave out `-a` to be asked which tools to set up. Needs Node.js 22.20 or later.

### With git, per tool

Clone the repo so that `SKILL.md` ends up at `<skills folder>/arcadeify/SKILL.md`.

| Tool | For you (all projects) | For one project | Use it |
|---|---|---|---|
| **Claude Code** | `~/.claude/skills/arcadeify` | `.claude/skills/arcadeify` | `/arcadeify`, or just ask |
| **Codex** (CLI, app, IDE) | `~/.agents/skills/arcadeify` | `.agents/skills/arcadeify` | `$arcadeify`, `/skills`, or just ask |
| **Antigravity** | `~/.gemini/config/skills/arcadeify` | `.agents/skills/arcadeify` | `/arcadeify`, or just ask |
| **Gemini CLI** | `~/.gemini/skills/arcadeify` or `~/.agents/skills/arcadeify` | `.gemini/skills/arcadeify` or `.agents/skills/arcadeify` | Just ask; Gemini activates it (check with `/skills list`) |
| **OpenCode** | `~/.config/opencode/skills/arcadeify` (also reads `~/.claude/skills` and `~/.agents/skills`) | `.opencode/skills/arcadeify` | Just ask, or mention `@arcadeify` |
| **Cursor** | `~/.cursor/skills/arcadeify` or `~/.agents/skills/arcadeify` | `.cursor/skills/arcadeify` or `.agents/skills/arcadeify` | Type `/` in Agent chat and pick it |
| **GitHub Copilot** (CLI, VS Code) | `~/.copilot/skills/arcadeify` or `~/.agents/skills/arcadeify` | `.github/skills/arcadeify` | `/arcadeify`, or just ask |

For example, for Codex:

```bash
git clone https://github.com/kingardor/arcadeify ~/.agents/skills/arcadeify
```

`~/.agents/skills` is the shared folder: Codex, Gemini CLI, OpenCode, Cursor and Copilot all
read it, so one clone there covers all five. Claude Code and Antigravity have their own folders.
To update later, run `git pull` inside the folder. For a project install, commit the folder so
your team gets it too.

### Claude apps (claude.ai, desktop)

[Download the ZIP](https://github.com/kingardor/arcadeify/archive/refs/heads/main.zip), unpack
it, rename the folder from `arcadeify-main` to `arcadeify` (the folder name must match the
skill's name), zip it again, then upload it where you manage skills: **Customize → Skills →
+ → Upload a skill** (on newer layouts, **Plugins → Add**). Code execution must be switched on
in Settings → Capabilities.

### No git

```bash
mkdir -p ~/.agents/skills/arcadeify && curl -L https://github.com/kingardor/arcadeify/archive/refs/heads/main.tar.gz | tar -xz --strip-components=1 -C ~/.agents/skills/arcadeify
```

Change the folder to the one your tool reads (see the table).

## Use

Ask in plain words: the skill picks itself up when you want a site that's bold, themed or
"not generic". Or call it by name (`/arcadeify` in Claude Code, Antigravity and Copilot,
`$arcadeify` in Codex).

> Arcadeify my portfolio. Here's my LinkedIn export and my GitHub.

> Restyle our product page so it feels like something, not another SaaS template.

The skill proposes two or three worlds first and shows the ones it threw away, so expect a
question before it builds. Give it real facts: it won't invent numbers.

## Files

| File | What's in it |
|---|---|
| `SKILL.md` | The method |
| `references/versus.md` | The fighting-game recipe: tokens, techniques, components, chat skin |
| `references/mint.md` | The collectible recipe: tokens, techniques, components, chat skin |
| `references/craft.md` | Rendering, performance and accessibility rules |
| `references/brief-template.md` | The design brief format |
| `examples/` | Three finished briefs and demo pages (not needed to run the skill) |

## Licence

MIT © Akash James. Use it, fork it, make loud websites. The skill copies genre conventions
only, and tells the agent never to copy a franchise's or brand's logos, characters or layouts.
