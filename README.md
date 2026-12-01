<div align="center">

<p align="center">
  <img src="docs/images/overview.png" alt="Terminal, Neo-Brutalism and Minimal UI previews" width="100%">
</p>

<p align="center"><b>English</b> | <a href="README.ja.md">日本語</a></p>

<h1 align="center">UI Template SKILL</h1>

<h3 align="center">Name a UI type. Your AI agent builds that look on a new site.</h3>

<p align="center">Three agent skills, one UI type each: Terminal, Neo-Brutalism and Minimal. Each one carries the exact colors, fonts, spacing, shadows and motion, plus a ready CSS file and an HTML example.</p>

<p align="center">
  <img alt="Skills: 3" src="https://img.shields.io/badge/skills-3-5cff8a?style=flat-square&labelColor=0a0e0b">
  <img alt="Plain CSS" src="https://img.shields.io/badge/CSS-no%20framework-ff4f8b?style=flat-square&logo=css3&logoColor=white">
  <img alt="Agent Skills" src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-ffd23f?style=flat-square&labelColor=14111f">
  <a href="https://github.com/Lapius7/ui-template-skill/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Lapius7/ui-template-skill?style=flat-square&color=e3b341&logo=github"></a>
  <a href="https://github.com/Lapius7/ui-template-skill/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/Lapius7/ui-template-skill?style=flat-square&color=3b82f6"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#the-three-skills">The three skills</a> ·
  <a href="#how-a-skill-is-laid-out">Layout</a> ·
  <a href="#notes">Notes</a>
</p>

</div>

---

Ask your agent for a look by name, for example: "Build the landing page in the `ui-neo-brutalism` style." It reads the skill, copies the CSS, and fills the example page with your content.

## Features

- **One skill, one UI type.** Pick the look; the skill does not mix styles.
- **Exact values.** Hex colors, font weights, border widths, shadow offsets, easing curves and delays are written down, not described.
- **Ready assets.** A plain CSS file and an HTML example per skill. No framework, no build step.
- **A do-not list.** Each skill says what breaks the look, such as blurred shadows in Neo-Brutalism.
- **Reduced motion.** Every CSS file honors `prefers-reduced-motion`.

## Quick start

Install all three with the [skills CLI](https://github.com/vercel-labs/skills):

```sh
pnpm dlx skills add Lapius7/ui-template-skill
```

Or copy one skill into your agent's skills folder:

```sh
git clone https://github.com/Lapius7/ui-template-skill
cp -r ui-template-skill/skills/ui-terminal ~/.claude/skills/
```

## The three skills

| Skill | Look |
|---|---|
| `ui-terminal` | Phosphor green on near-black, IBM Plex Mono, CRT scanlines, `ls -l` lists, `[ buttons ]`, a blinking caret |
| `ui-neo-brutalism` | 3px ink borders, hard offset shadows, flat pastel cards, tilted highlight words, springy hover |
| `ui-minimal` | White, light type, wide letter-spacing, hairline rules, slow blur-in, rows that open on hover |

<details>
<summary>What each skill pins down</summary>

| | Terminal | Neo-Brutalism | Minimal |
|---|---|---|---|
| Fonts | IBM Plex Mono (+ Plex Sans JP) | Space Grotesk, M PLUS Rounded 1c | Zen Kaku Gothic New, Inter |
| Background | `#0a0e0b` | `#e8e0ff` | `#fff` |
| Accent | `#5cff8a` | `#ff4f8b` `#6ee7b7` `#ffd23f` | none, type weight only |
| Corners | square | 12–22px | none |
| Shadows | none, text glow only | hard, 3–11px, never blurred | none |
| Motion | linear 0.2s row slide, `steps(1)` caret | overshoot easing `cubic-bezier(.34,1.56,.64,1)` | long `cubic-bezier(.16,1,.3,1)`, 1.1–1.6s |

</details>

## How a skill is laid out

```text
skills/ui-<type>/
├── SKILL.md          # tokens, layout, components, motion, do-not list
└── assets/
    ├── <type>.css    # plain CSS: variables and components, prefixed classes
    └── example.html  # a small page that uses every part
```

Class names carry a prefix (`t-`, `nb-`, `mn-`), so a type can sit next to other styles.

## Notes

> [!NOTE]
> The examples load fonts from Google Fonts. Self-host them if your site must work offline.

> [!NOTE]
> The values come from three designs on [skills.lapius7.com](https://skills.lapius7.com): `/2` Terminal, `/4` Neo-Brutalism, `/10` Minimal. Detail-page classes (`.t-bar`, `.nb-panel`, `.mn-detail`) and phone widths have not been compared against the originals.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).
