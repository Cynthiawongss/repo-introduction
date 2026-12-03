# Preferences

The skill itself is neutral. Taste lives here, one file per person, so the same skill works for its author and for anyone else.

## How a file is chosen

1. A file whose name starts with the GitHub username of the repository owner or of the user (for example `Cynthiawongss.zh-CN.md`).
2. Otherwise `local.md` in this folder (ignored by git in this repository, so a personal copy is never published by accident).
3. Otherwise none: the skill uses its own defaults (one README in the existing or the user's language, the smallest depth the request needs, no house style).

Never apply someone else's file to a different user. Explicit instructions in the current request beat any file.

## Writing your own

Copy the block below into `local.md` (or `<your-github-username>.md`), keep the lines you care about and delete the rest. Any language is fine.

```markdown
# Preferences of <name>

## Working
- Talk to me in: <language>
- README languages: <one language | primary + second, e.g. English README.md + README.zh-CN.md>
- Default depth: <Text | Standard | Full>
- Ask before: <e.g. pushing, creating repositories>
- Report format: <what you want in every report>

## Writing
- Tone: <e.g. plain, no superlatives>
- Avoid in examples: <e.g. real names, certain domains>
- Never on the public page: <e.g. analytics, internal links>

## Visuals
- Like: <styles, references>
- Reject: <styles you keep turning down>
- Covers must differ per project in: <metaphor, palette, composition>
```

The file that ships here, [Cynthiawongss.zh-CN.md](Cynthiawongss.zh-CN.md), is the author's, kept as a real example.
