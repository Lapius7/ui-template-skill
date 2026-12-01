<div align="center">

<p align="center"><b>English</b> | <a href="README.ja.md">日本語</a></p>

<h1 align="center">UI Template SKILL</h1>

<h3 align="center">Hand your AI agent a UI type, get that look on a new site.</h3>

<p align="center">Three skills, one UI type each: Terminal, Neo-Brutalism and Minimal. Every skill ships exact colors, fonts, spacing, shadows and motion values, plus a ready CSS file and an HTML example.</p>

<p align="center">
<img alt="skills: 3" src="https://img.shields.io/badge/skills-3-5cff8a?style=flat-square&labelColor=0a0e0b">
<img alt="plain CSS" src="https://img.shields.io/badge/CSS-no%20framework-ff4f8b?style=flat-square&logo=css3&logoColor=white">
<img alt="Agent Skills" src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-ffd23f?style=flat-square&labelColor=14111f">
<img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-ready-e8833a?style=flat-square">
</p>

<p align="center">
<a href="#quick-start">Quick start</a> · <a href="#the-three-skills">The three skills</a> · <a href="#how-a-skill-is-laid-out">Layout</a> · <a href="#origin">Origin</a>
</p>

</div>

## Quick start

Install all three with the [skills CLI](https://github.com/vercel-labs/skills):

```sh
pnpm dlx skills add Lapius7/ui-template-skill
```

Or copy a skill by hand into your agent's skills folder:

```sh
git clone https://github.com/Lapius7/ui-template-skill
cp -r ui-template-skill/skills/ui-terminal ~/.claude/skills/
```

Then ask for a type by name:

> Build the landing page with the `ui-neo-brutalism` look.

## The three skills

| Skill | Look | Preview |
|---|---|---|
| `ui-terminal` | Phosphor green on near-black, IBM Plex Mono, CRT scanlines, `ls -l` lists, `[ buttons ]`, blinking caret | <img src="docs/images/terminal.png" alt="Terminal preview" width="320"> |
| `ui-neo-brutalism` | 3px ink borders, hard offset shadows, flat pastel cards, tilted highlight words, springy hover | <img src="docs/images/neo-brutalism.png" alt="Neo-Brutalism preview" width="320"> |
| `ui-minimal` | White, light-weight type, wide letter-spacing, hairline rules, slow blur-in, rows that open on hover | <img src="docs/images/minimal.png" alt="Minimal preview" width="320"> |

<details>
<summary>What each skill pins down</summary>

| | Terminal | Neo-Brutalism | Minimal |
|---|---|---|---|
| Fonts | IBM Plex Mono (+ Plex Sans JP) | Space Grotesk, M PLUS Rounded 1c | Zen Kaku Gothic New, Inter |
| Background | `#0a0e0b` | `#e8e0ff` | `#fff` |
| Accent | `#5cff8a` | `#ff4f8b` `#6ee7b7` `#ffd23f` | none (type weight only) |
| Corners | square | 12–22px | none |
| Shadows | none (text glow only) | hard, 3–11px, never blurred | none |
| Motion | linear 0.2s row slide, steps(1) caret | overshoot easing `cubic-bezier(.34,1.56,.64,1)` | long `cubic-bezier(.16,1,.3,1)`, 1.1–1.6s |

</details>

## How a skill is laid out

```text
skills/ui-<type>/
├── SKILL.md          # tokens, layout, components, motion, do-not list
└── assets/
    ├── <type>.css    # plain CSS: variables + components, prefixed classes
    └── example.html  # a small page that uses every part
```

An agent reads `SKILL.md`, copies the CSS file, and adapts `example.html` to the new site's content. Class names are prefixed (`t-`, `nb-`, `mn-`) so a type can sit next to other styles.

> [!NOTE]
> Fonts load from Google Fonts in the examples. Self-host them if your site needs to work offline.

## Origin

The values come from three designs on [skills.lapius7.com](https://skills.lapius7.com): `/2` (Terminal), `/4` (Neo-Brutalism), `/10` (Minimal). Site-specific content is left out.
