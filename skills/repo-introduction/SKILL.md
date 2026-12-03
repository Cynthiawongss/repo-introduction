---
name: repo-introduction
description: Write, review, update or rebuild a project's GitHub introduction from the real project - a README in one language or a language pair (for example English README.md plus Chinese README.zh-CN.md), real screenshots, a cover, About/topics and release notes - and publish it when authorised. Use when the user asks for a README, project introduction, release notes or GitHub homepage (项目说明, 项目介绍, 仓库说明, 发布说明, 首页图, 封面, 截图), wants a README brought up to date after code changes, wants a repo cover or screenshots, or asks you to judge or improve a README someone else (or another AI) wrote.
---

# Introduce a repository so a stranger gets it

A README is the project's front door. After one read, a stranger should be able to say what it does, for whom, what they get, how to start, and what is not real yet. A cover should make them understand the product faster, never mistake it for another kind of product.

Work from the project, not from memory or the conversation. Every label, number, path and claim on the page must trace to the code, the running app or a document. Talk to the user in their language. Explicit current instructions beat everything in this skill.

## 0. Set up the job

Settle four things before you start. Ask only about what the request and the preferences leave open, in one short message.

**Preferences.** Look in [preferences/](preferences/README.md) for a file for this user: one whose name starts with the repository owner's or the user's GitHub username, otherwise `preferences/local.md`. If one exists, read it; its defaults replace the defaults in this skill. If none exists, use the defaults here and do not apply anyone else's file.

**Mode.**

| Mode | When | What you do |
|---|---|---|
| Write | a new README, or a rebuild | §1 to §7 |
| Update | the code changed after the README was written | [Update mode](#update-mode) |
| Review | "is this good?", a draft from someone else | [Review mode](#review-mode): report first, change only after the user agrees |
| Release notes | a version is being tagged or released | [Release notes](#release-notes) |

**Depth.** Choose the smallest depth that covers the request, and say which one you chose.

| Depth | Includes | Typical request |
|---|---|---|
| Text | README, About, topics | "write a README"; nothing runnable; little time |
| Standard | Text + real screenshots or real terminal output | an app, site or CLI that runs |
| Full | Standard + a cover | the user asks for a cover, a homepage image or a launch |

Publishing is not a depth. It happens only when authorised (§6); note exactly what was authorised (new or existing repository, account, visibility).

**Languages.** Default: one README, in the language of the existing README, otherwise the user's language. Use two languages when the user or the preferences ask for it: the primary in `README.md`, the second in `README.<lang>.md` (for example `README.zh-CN.md`), with switch links at the top of both. Same facts, numbers, commands and images; each written naturally, not translated word for word.

### Stop and ask, or just do

| Stop and ask | Just do |
|---|---|
| Publishing: where, which account, what visibility | Reading, running, drafting, local edits already in scope |
| Spending paid credits (image generation, paid APIs) | Re-rendering, re-capturing, fixing your own mistakes |
| The cover subject, and approving a cover | Showing the next candidate after feedback |
| Renaming or repositioning something the user accepted | Correcting wrong labels, numbers and broken links |
| Using a design idea you could not trace to a source | Using design ideas that cite a file or the user's words |
| Any change in Review mode | Changes the user has already asked for |
| Replacing a published, approved README or cover | Proposing a new candidate next to it |

## 1. Read the project

Read the source, the existing README and any handoff notes. Run the app or tool when you can. Fill [the project brief](templates/project-brief.md) as working notes: user and situation, input, actual behaviour, output, how to start, dependencies, what is simulated or sample data, what is untested, licence. Unknown stays unknown. Keep names the user already accepted. Projects that are not web apps (CLI, library, monorepo, research, private, cannot run): see [method §5](references/method.md#5-make-the-repository-usable).

**Find the design idea, with its source.** A few ideas usually explain why a project is the way it is. Look in its rules (AGENTS.md, CLAUDE.md, handoff notes), comments that state principles, the owner's words, and the UI itself (fonts, colour tokens, recurring marks). Write each as one sentence plus where it came from, for example "a cover is a real crop of the theme's own print, never a separate illustration (src/covers.js:12)". An idea without a source is your guess: confirm it with the user before it shapes the README or the cover. Sourced ideas are explained to the visitor and are hard constraints for the cover.

When another assistant already wrote a draft or a handoff, verify it against the code before reusing anything. Keep what holds up; do not rewrite good work for the sake of it.

If the local checkout has someone else's unpushed work or has diverged from the remote, work in a separate worktree from the remote branch (`git worktree add -b docs/… <path> origin/main`) so neither line of work is touched.

## 2. Write the README

Start from [the English template](templates/README.en.md) or [the Chinese template](templates/README.zh-CN.md) (for other languages, follow the same structure) and delete what does not apply, including the language switch when there is one language. Default order: name → language switch → one-line outcome → cover or first screenshot → what you can do (a table) → one worked example → get started → limits. Details: [method](references/method.md).

- Lead with the user's outcome and one real example (input → what happens → result), not a feature list.
- When the product has a sourced design idea, explain it in a short section with a screenshot that proves it.
- Quote UI labels exactly as the app shows them, and check them in the source.
- Say plainly what is not real yet: local-only storage, demo checkout, sample data, untested platforms.
- No chat history, assistant credits, model names or internal approvals on the public page.

## 3. Make the visuals (Standard and Full)

Read [visuals](references/visuals.md) before making any image. Three kinds of picture, never passed off as each other:

| Kind | What it is | Label |
|---|---|---|
| Screenshot | Pixels from the real running app, or real terminal output | Say the data is fictional sample data |
| Cover | Concept picture of what the product means | "Concept illustration, not a screenshot" when it could be mistaken for one |
| Diagram | Structure or flow | none needed |

**Screenshots.** Write a shot list ([example](templates/shots.example.json)) and run `node scripts/shoot.mjs shots.json`. Enter fictional sample data through the real UI, capture only after the page stops moving (the script prints `MOVING` otherwise), at one fixed viewport, in the README's language and theme. Open every image. For a CLI, paste real output from a real run into a code block; make an image only when colour or layout matters.

**Cover (Full only), in order of preference:**
1. **Compose real material** (screenshots, real output, code lines, data) with type and callouts in [the cover template](templates/cover.html), captured with `shoot.mjs`. The default for most projects.
2. **Render from the project's own code** when the product draws something distinctive (3D, maps, generated images). It is accurate by construction but costs more (reading the render code, running the dev server); say so before choosing it.
3. **AI image generation** only for what code cannot draw (photographic people, lifestyle scenes). Ask before spending credits. Never let it draw UI or text, never present it as the product.

Before showing a cover: render, open it yourself, list what is weak, fix, render again. Show **one numbered candidate** at a time, with the project name, what it expresses and the weaknesses you still see. After feedback, change only what the user named. "I like this style" is not approval; only "this one" is. After three rounds without approval, stop iterating: separate what is wrong with the subject from what is wrong with the style, restate the brief, and offer to ship with a screenshot in the cover's place meanwhile.

## 4. Assemble

- Cover at `assets/hero.png`, 1920×1080 (keep a 3840×2160 copy when useful); screenshots at `assets/01-….png` onward.
- Commit the cover source (for example `assets-src/`) with a one-line render command. Candidates and prompts stay out of the public tree.
- Prepare About, topics and homepage with [repository metadata](templates/repository-metadata.md).

## 5. Check

1. `python3 scripts/check_readme.py <repo> --source <code folder>` for a pair, or add `--single` for one language. It fails on broken links or images, local absolute paths, placeholders and missing language switches, and warns on cross-language differences and bold or code terms not found in the source. Resolve every FAIL; look at every WARN.
2. **Stranger test.** Give a fresh reader only the first screen (title, one-liner, cover, first paragraph): a subagent without the conversation if the host has one, otherwise reread it cold yourself. It must answer: what is it, who is it for, what do I get, how do I start, what is not real yet. Every wrong or missing answer is a fix.
3. [The acceptance checklist](references/acceptance-checklist.md). Record visual and functional checks separately; never report a check you did not run.

## 6. Publish, only as authorised

- Asked for a **new repository**: create it (`gh repo create`), then push. Never reuse or overwrite an existing one.
- Existing repository: `git fetch` first; if the remote is ahead, merge before pushing and say so.
- After pushing, verify the remote: the README GitHub serves (`gh api repos/OWNER/REPO/readme`), image and file URLs return 200, About and topics are set, Pages or CI runs started or passed.
- If something failed part-way, report which stage succeeded and which did not.

## 7. Report

In the user's language: mode and depth, what changed, the files, what was verified and how, what was not, the selected cover number, and the git state (committed? pushed? which commit?). Do not ask for confirmation of ordinary reversible edits already in scope.

## Update mode

1. Find the last README change: `git log -1 --format=%H -- README.md`.
2. See what changed since: `git log --oneline <sha>..HEAD` and `git diff --stat <sha>..HEAD`.
3. Map each change to what it touches on the page: labels, counts, commands, screenshots, limits, examples.
4. Edit only those parts, in every language. Re-capture only the screenshots whose screens changed.
5. Run §5. Report which sections changed and why, and which you checked and left alone.

## Review mode

Review as a product manager with [the review rubric](references/readme-review.md): read it as a stranger, check claims against the code, open every image. Report what works, what is wrong (with evidence) and what you propose to change, then wait. If the user already asked you to fix it, fix, then report each change.

## Release notes

Write from the commits and diff since the previous tag (`git log <prev-tag>..HEAD`), not from the conversation: what this version lets the user do, what is in it, how to install or upgrade, breaking changes, what was verified, important limits. Same language rules as the README. Create the GitHub release only when authorised (§6). Template: the Release part of [repository metadata](templates/repository-metadata.md).

## Files

- [preferences/](preferences/README.md): per-user defaults (languages, tone, visual taste); how to add your own
- [references/method.md](references/method.md): positioning, page structure, examples, two languages, project types
- [references/visuals.md](references/visuals.md): screenshots, covers, the render-review loop
- [references/readme-review.md](references/readme-review.md): product review rubric
- [references/acceptance-checklist.md](references/acceptance-checklist.md): delivery checks
- [references/lessons.md](references/lessons.md): transferable judgements from seven real projects
- `templates/`: README (en, zh-CN), project brief, cover brief, cover.html, shots.example.json, repository metadata
- `scripts/shoot.mjs`: screenshots and cover capture through local Chrome (Node 22+, no packages)
- `scripts/check_readme.py`: README checks, one language or a pair (Python 3, standard library)
