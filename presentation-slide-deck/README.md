# Slide Deck Skills for Claude

Two skills that make Claude build slide decks people can learn from: trees and flows, pictures with real text beside them, and what/why/how on the page, not one-line captions on empty slides.

| | `research-slide-deck` | `presentation-slide-deck` |
|---|---|---|
| **For** | Studying a topic in full | Presenting it live |
| **Length** | As long as the topic needs | About 20 slides, 30-40 minutes |
| **Linking lines** | Under the title, plus a "Next" line | One short line under the title |
| **Speaker notes** | Sources and image credits | None; credits go in a separate file |

They work as a pair: build the full deck first, then ask for a presentation version of it.

## What's in this repo

```
├── README.md
├── LICENSE
├── research-slide-deck.zip
├── presentation-slide-deck.zip
├── research-slide-deck/
│   └── SKILL.md
└── presentation-slide-deck/
    └── SKILL.md
```

## Install

Each skill works on its own, so install one or both.

### Claude app (web or desktop)

1. Download `research-slide-deck.zip`, `presentation-slide-deck.zip` or both.
2. In Claude, open **Customize > Skills**, click **+**, then **Create skill > Upload a skill**. In some versions this is under **Plugins > Add > Upload plugin**.
3. Upload one ZIP at a time and switch the skill on.

Skills need code execution and file creation to be enabled in your settings.

### Claude Code

Run this from the folder where you cloned the repo:

```bash
mkdir -p ~/.claude/skills
cp -r research-slide-deck presentation-slide-deck ~/.claude/skills/
```

## Use

Ask in plain words.

Full study deck:

> Research the Mughal Empire and make me a PPT that explains it completely.

Deck to present:

> Make me a presentation on the Mughal Empire that I can give in 30 minutes.

Shorten a deck you already have (attach it):

> Shorten this deck so I can present it.

If Claude picks the wrong skill, name the one you want: "use the presentation-slide-deck skill".

## Change them

The instructions are in each folder's `SKILL.md`. After editing, rebuild the ZIPs:

```bash
rm -f *.zip
zip -r research-slide-deck.zip research-slide-deck
zip -r presentation-slide-deck.zip presentation-slide-deck
```

## Good to know

Claude can still get facts wrong. Check anything important before you present it, and check image licences before you publish a deck.

## Licence

MIT. See `LICENSE`.
