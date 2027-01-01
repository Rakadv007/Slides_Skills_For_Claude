# Research Slide Deck: a skill for Claude

Ask Claude to research a topic and get a deck people can learn from: family trees and flows, pictures with real text beside them, what/why/how on every page, and lines that link each slide to the next.

## What it does

- Compares several trustworthy sources and shows where they disagree
- Puts a tree, flow, timeline, map or table on nearly every slide
- Covers what, why and how, with extra slides for background
- Avoids empty slides with one-line captions
- Tells Claude to check every slide before delivering

## Install

### Claude app (web or desktop)

1. Download `research-slide-deck.zip` from this repo.
2. In Claude, open **Customize > Skills**, click **+**, then **Create skill > Upload a skill**. In some versions this is under **Plugins > Add > Upload plugin**.
3. Upload the ZIP and switch the skill on.

Skills need code execution and file creation to be enabled in your settings.

### Claude Code

Run this from the folder where you cloned the repo:

```bash
mkdir -p ~/.claude/skills
cp -r research-slide-deck ~/.claude/skills/
```

## Use

Ask in plain words:

> Research the Mughal Empire and make me a PPT that explains it completely.

If Claude doesn't pick the skill up, name it: "use the research-slide-deck skill".

## Change it

All the instructions are in `research-slide-deck/SKILL.md`. After editing, rebuild the ZIP:

```bash
zip -r research-slide-deck.zip research-slide-deck
```

## Licence

MIT. See `LICENSE`.
