# repo-introduction

English · [简体中文](README.zh-CN.md) · [Install](docs/INSTALL.md) · [Worked example](examples/ringcay.md) · [Changelog](CHANGELOG.md)

**Turn a real project into a GitHub homepage a stranger understands: a README in one or two languages, real screenshots and, when you want one, a cover, with every claim checked against the code.**

![The cover of this repository: a README page for the ringcay project, with lines from its caption, a button label, a number and a screenshot to the evidence behind each one: the concept cover, the line of code with that label, the catalogue count and the real app screenshot.](assets/hero.png)

*Concept illustration made with this skill's own cover template. The page and screenshots in it are from [ringcay](https://github.com/Cynthiawongss/ringcay).*

A skill for Claude and other agents that read `SKILL.md`. It reads the code first. Then, depending on what you ask, it writes a README or brings one up to date, reviews someone else's, takes real screenshots, makes a cover or writes release notes. It publishes only when you have said so.

## What it holds itself to

| Rule | How |
|---|---|
| Outcome first, then one concrete example | The page order and templates start with what the user gets and one input → result example |
| Labels and numbers come from the code | `check_readme.py --source` warns on every bold label or code term it cannot find in the source |
| A stranger understands the first screen | A fresh reader sees only the first screen and must say what it is, for whom, how to start and what is not real yet |
| Screenshots show the finished, real app | `shoot.mjs` captures at a fixed viewport and prints `MOVING` if the page has not settled |
| Covers say the right thing | Built from real material or the product's own code; one numbered candidate at a time; feedback changes only what you named |
| You stay in control | Reviews are reports until you agree; paid credits, cover approval and publishing always wait for you |

## Modes and depth

| Mode | Ask for it like this |
|---|---|
| Write | "Write the README for this project." |
| Update | "The code changed since the README; bring it up to date." |
| Review | "Another AI wrote this README. Is it good?" (you get a report first) |
| Release notes | "Write the notes for v1.2." |

Depth is the smallest that covers the request: **Text** (README, About, topics), **Standard** (plus real screenshots or terminal output) or **Full** (plus a cover). It tells you which one it chose.

## Example: ringcay

[ringcay](https://github.com/Cynthiawongss/ringcay) is a web prototype where a ring grows into a small 3D island that holds a couple's or friends' memories. This is the case the method was written from, so it came before the skill itself; earlier generated covers had been rejected as too cute, too grey or off-topic.

| Step | What happened |
|---|---|
| Brief | Read the handoff and the owner's own words: couples and friends, daytime, warm, mature rather than cute; keep the "world inside a ring" idea |
| Cover | Rendered with the app's own Three.js ring and island code. Callouts link the bench, the long table, the engraving and the stones to their stories |
| Review loop | Several render → look → fix rounds before showing candidate 01, with its remaining weaknesses listed |
| Feedback | "The band is a bit plain." Only the band changed: an aquamarine, five small stones, a vine engraving, beaded edges. Approved |
| README | The existing draft was kept after its labels and counts were checked against the code; the unapproved cover was replaced and a screenshot taken mid-animation was dropped |
| Publish | Merged two new remote commits, pushed, verified the served README and images |

[Read the whole case →](examples/ringcay.md)

## Install

**Claude Code:** copy the skill folder into your skills directory.

```sh
git clone https://github.com/Cynthiawongss/repo-introduction.git
cp -R repo-introduction/skills/repo-introduction ~/.claude/skills/
```

**Claude apps:** download `repo-introduction-skill.zip` from the [latest release](https://github.com/Cynthiawongss/repo-introduction/releases/latest) and upload it under Settings → Capabilities → Skills.

Other hosts and updating: [docs/INSTALL.md](docs/INSTALL.md).

## Your own preferences

The skill is neutral by default: one README in your language, no house style. To make it yours, write `preferences/local.md` inside the skill folder (README languages, default depth, tone, visual likes and dislikes). [preferences/README.md](skills/repo-introduction/preferences/README.md) has a template. The author's own file ships as an example and is only used for her repositories.

## What is inside

| Path | Purpose |
|---|---|
| [`SKILL.md`](skills/repo-introduction/SKILL.md) | Set-up (mode, depth, languages, when to ask) → read → write → visuals → assemble → check → publish → report |
| [`preferences/`](skills/repo-introduction/preferences/README.md) | Per-user defaults and a template for your own |
| [`references/method.md`](skills/repo-introduction/references/method.md) | Positioning, page structure, examples, two languages, non-web projects |
| [`references/visuals.md`](skills/repo-introduction/references/visuals.md) | How screenshots and covers are made and reviewed |
| [`references/readme-review.md`](skills/repo-introduction/references/readme-review.md) | Reviewing a README as a product manager |
| [`templates/cover.html`](skills/repo-introduction/templates/cover.html) | 1920×1080 editorial cover layout with computed callouts and grain |
| [`scripts/shoot.mjs`](skills/repo-introduction/scripts/shoot.mjs) | Screenshots and cover capture through your local Chrome |
| [`scripts/check_readme.py`](skills/repo-introduction/scripts/check_readme.py) | Links, images, local paths, language parity, labels found in source; one language or a pair |

## Requirements and limits

- The scripts need **Node 22+** and a local **Chrome, Chromium, Edge or Brave** (`shoot.mjs`), and **Python 3** (`check_readme.py`). No packages to install.
- Fonts in the cover template load from Google Fonts, so rendering needs internet access.
- `check_readme.py` finds mechanical problems only. It cannot judge whether the writing is good or the cover fits.
- Evidence so far: ringcay (done before the skill existed), this repository, and a fresh-session Write/Standard run on [squish](https://github.com/Cynthiawongss/squish) (including `shoot.mjs`, `check_readme.py`, the Stranger Test, and GitHub Pages publishing). Update, Review and Release notes modes, as well as CLI or library projects, remain to be tested in fresh sessions. `shoot.mjs` was tested with Chrome on macOS only. See [validation](validation/README.md).
- `shoot.mjs` captures browsers only; CLI projects use real output in code blocks.
- AI image generation is optional and never used without asking first; the skill does not bundle any image model.

## Credits and licence

The method was distilled from introducing seven real repositories in November 2026. MIT licence; see [LICENSE](LICENSE).
