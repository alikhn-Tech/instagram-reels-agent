# Instagram Reels Agent: Hooks, Editing, Trending Sounds & Captions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757) ![claude.ai](https://img.shields.io/badge/claude.ai-skill-D97757) ![Skills](https://img.shields.io/badge/skills-5-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green)

**Instagram Reels agent team for Claude: five skills for small brands that write reel hooks and scripts, edit reels with ffmpeg, pick trending sounds, write captions and review daily performance.**

> Part of **[ai-agent-skills](https://github.com/alikhn-Tech/ai-agent-skills)**: 31 free skills for freelancers and small businesses, one install.

## Quick start

```bash
git clone https://github.com/alikhn-Tech/instagram-reels-agent.git && mkdir -p ~/.claude/skills && cp -r instagram-reels-agent/skills/* ~/.claude/skills/
```

Then open Claude Code and ask: "Make today's reel for our best-selling product"

**Who it's for:** Small product brands (handmade, fashion, accessories, beauty, food) and the freelancers who run their Instagram.

## What it does

- reel-team: runs everyone in order, writes the caption, does a senior review and asks the owner for one yes.
- reel-hooks: hooks, scripts and shot lists for the first 2 seconds and the payoff.
- reel-editor: quality-checks raw footage and edits it into 9:16 reels with ffmpeg (beat cuts, colour, text, end card).
- reel-music: fresh trending-sound picks or a licensed royalty-free track, with the right posting route.
- reel-daily-check: reads the numbers, picks the posting time and writes what the next reel should change.
- All five share one hook library, so the team learns from every post. Nothing is posted without the owner's approval.

## Skills in this repo

| Skill | What it does |
|---|---|
| `reel-daily-check` | Daily Instagram performance check for a product brand: reads recent reels' and posts' numbers, ranks them against the ranking rules, picks the best posting time and says what the next reel should change; writes learnings to the hook library. |
| `reel-editor` | Quality-check, edit and brand-check a product brand's raw videos and photos into finished Instagram Reels and posts with ffmpeg (9:16, hooks, beat cuts, colour, end card), write the caption, and post only after the owner's written approval. |
| `reel-hooks` | Write scroll-stopping hooks, scripts, shot lists and posting plans for Instagram Reels of a small product brand; use before editing or captioning any Reel. |
| `reel-music` | Pick and set the music for every Instagram Reel of a product brand before posting: fresh trending-sound picks matched to the product and the owner's taste, or a licensed royalty-free track built into the video. |
| `reel-team` | Lead skill for an Instagram Reels team for small product brands: runs the hook strategist, editor, sound agent, caption and senior review in order, gets the owner's one yes, then posts or hands over for posting. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/instagram-reels-agent.git
mkdir -p ~/.claude/skills
cp -r instagram-reels-agent/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

### Set up

- Copy templates/brand.md and templates/hook-library.md into a reels/ folder in your project and fill in brand.md first.

## Example prompts

- "Make today's reel for our best-selling product"
- "Run the daily check on last week's reels"
- "Pick a trending sound for this reel"

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Credits

Adapted from the short-form video reference in coreyhaines31/marketingskills (used in reel-hooks) ([source](https://github.com/coreyhaines31/marketingskills)) by Corey Haines, MIT License. Rewritten and extended for this repo.

## Contributing

Found a bug or have an idea? Open an issue, or read [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).

---

If this skill saves you time, a ⭐ star helps other freelancers find it.

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
