<p align="center">
  <img src="assets/social-preview.png" alt="Bible Skill — six skills that research, audit and sharpen a sermon without writing it" width="100%">
</p>

<h1 align="center">Bible Skill</h1>

<p align="center">
  <a href="https://bible-skill.com"><img alt="site" src="https://img.shields.io/badge/site-bible--skill.com-f5c84c?style=flat-square&labelColor=0a0a0a"></a>
  <a href="#catalog"><img alt="six skills" src="https://img.shields.io/badge/skills-6-ededed?style=flat-square&labelColor=0a0a0a"></a>
  <a href="https://agentskills.io/specification"><img alt="Agent Skills contract" src="https://img.shields.io/badge/contract-Agent%20Skills-ededed?style=flat-square&labelColor=0a0a0a"></a>
  <a href="https://github.com/AndresArreguy/bible-skill/releases"><img alt="version" src="https://img.shields.io/github/v/tag/AndresArreguy/bible-skill?style=flat-square&labelColor=0a0a0a&color=f5c84c&label=version"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/github/license/AndresArreguy/bible-skill?style=flat-square&labelColor=0a0a0a&color=f5c84c&label=license"></a>
  <img alt="zero sermons written by a machine" src="https://img.shields.io/badge/sermons%20written%20by%20AI-0-f5c84c?style=flat-square&labelColor=0a0a0a">
</p>

<p align="center"><a href="README.md">← Versión en español</a></p>

Skills for AI agents devoted to Bible study and sermon preparation, with a confessional Reformed
framework and historic-redemptive hermeneutics.

Each skill is a directory holding a `SKILL.md` and follows the [Agent Skills](https://agentskills.io/specification)
contract, so it runs in Pi, Claude Code and any compatible harness.

> The project is written in Spanish, including the skills themselves and every prompt they produce.
> This file mirrors `README.md` for readers who don't speak it; the Spanish file is the source of truth.


## Catalog

| Skill | What it does | When it triggers |
|---|---|---|
| [`sermon-research`](skills/sermon-research/SKILL.md) | Exegetical report: context, lexicon, redemptive history, theological claims, difficulties | The user asks for exegesis, a word or concept study, or research ahead of preaching |
| [`homiletic-determination`](skills/homiletic-determination/SKILL.md) | Diagnoses the text and recommends a primary and secondary homiletical method | There is a text and/or a Big Idea already and the structure is still undecided |
| [`outline-doctor`](skills/outline-doctor/SKILL.md) | Audits an outline: contradictions, theological inconsistencies, logical gaps, points with no text behind them | An outline or written sermon exists and it has to be reviewed before preaching |
| [`text-improver`](skills/text-improver/SKILL.md) | Proposes arguments that shore up the idea: missing premises, objections, evidence | The sermon collapses when people hear it and the argument needs strengthening |
| [`series-architect`](skills/series-architect/SKILL.md) | Narrative arc of a series: one governing Big Idea, acts and the function of each message | A multi-message cycle has to be planned, or several texts tied together |
| [`biblical-connections`](skills/biblical-connections/SKILL.md) | Map of canonical connections for personal and devotional study | A verse is shared and its connections are wanted (cross-cutting, not homiletical) |

## Typical flow

```
sermon-research ──► homiletic-determination ──► (preacher's outline)
                                                        │
                                        ┌───────────────┼───────────────┐
                                        ▼               ▼               ▼
                                  outline-doctor   text-improver   series-architect
                                  (consistency)    (argument)      (multiple messages)

biblical-connections  ← cross-cutting, devotional study
```

`series-architect` can go first when the starting point is a series rather than a text.

## What the suite does not do

**It does not write the sermon.** No skill drafts the manuscript: `sermon-research` produces the
exegetical report, `homiletic-determination` recommends the method, `outline-doctor` audits,
`text-improver` brings arguments and `series-architect` orders the series. The preacher writes the
sermon, and if you ask a skill for the manuscript it will tell you so (or it should) instead of
inventing a voiceless sermon for you.

Nor does it pick doctrine, eschatological positions or personal application for you: it flags
debates, points out risks and hands back questions so you can decide.

## Installation

**Any agent**, through the skills CLI (Cursor, Codex, Gemini CLI, Copilot, OpenCode, Windsurf,
Cline, Roo, Kiro, Qwen, Trae and ~70 more, Pi and Claude Code included):

```bash
# every detected agent
npx skills add AndresArreguy/bible-skill -g -y --all

# or pick which ones
npx skills add AndresArreguy/bible-skill -g -y -a pi -a claude-code

# list without installing anything and exit
npx skills add AndresArreguy/bible-skill --json -y
```

`--all` is shorthand for `--skill '*' --agent '*' -y`. It symlinks by default; add `--copy` if your
system or agent does not follow links.

**Claude Code**

```bash
/plugin marketplace add AndresArreguy/bible-skill
/plugin install bible-skill@bible-skill
```

**Pi**

```bash
pi install git:github.com/AndresArreguy/bible-skill
# pinned version (recommended in production)
pi install git:github.com/AndresArreguy/bible-skill@v2.0.0
```

> Tags `v1.0.0` and earlier predate the rename: they install a package that reports itself as
> `biblicos`. For the new brand, pin `v2.0.0` or later.

**Manual**: copy or link `skills/<name>/` into `~/.agents/skills/` (global) or the project's
`.agents/skills/`.

## Contract

Every skill satisfies the [Agent Skills](https://agentskills.io/specification) contract: valid
frontmatter, `name` matching the directory, `description` within limits and internal references that
exist. Before merging, run through the checklist in [`CONTRIBUTING.md`](CONTRIBUTING.md) (Spanish).

To confirm an agent actually loaded them, don't assume it: force the load with `/skill:<name>` (Pi and
Claude Code), and in Pi `pi list` shows the installed package.

## Layout

```
bible-skill/
├── skills/<name>/SKILL.md       # instructions + frontmatter
│   └── references/              # detail read on demand
└── package.json                 # Pi package
```

## Framework

The skills assume a confessional Reformed/Calvinist framework and a Christ-centred
historic-redemptive reading. That framework is explicit in every skill and it is not neutral: if you
need another tradition, the files are plain text and editable, but the output will change.

## Credits

- **Andres Arreguy** — author and maintainer · [@AndresArreguy](https://github.com/AndresArreguy)
- **Jonatan Jaime** — author and maintainer · [@jony-jaime](https://github.com/jony-jaime)

Site: <https://bible-skill.com>

## License

[MIT](LICENSE) © 2026 Andres Arreguy. The biblical connections and the cited sources belong to their
authors; the skill text may be reused and adapted with attribution.
