# Remove AI writing signs

A Claude skill that rewrites your writing so it no longer shows the signs of AI writing listed in Wikipedia's guide [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WP:AISIGNS), and that can check the guide for new signs and update itself.

## What it does

- **Rewrite:** give Claude a draft and ask it to "remove the AI signs", "make this sound human" or "de-AI this". It finds each sign (puffed-up significance, AI vocabulary, rule of three, "not just X but Y", vague "associated with", hedging disclaimers, leftover chatbot lines, placeholders, Markdown debris, tracking parameters in links and more), fixes the underlying problem rather than swapping words, and tells you what it changed.
- **Check only:** ask "does this sound like AI?" to get a list of signs with the exact phrases, without a rewrite.
- **Update:** ask it to "check the Wikipedia guide for new AI signs". It compares the live guide with its catalog, adds new signs, and opens a pull request here (or proposes the change to your saved skill).

It also avoids the tells that over-correcting creates, such as stripping every dash until the text has nothing but commas and periods.

## Files

```
skills/remove-ai-writing-signs/
  SKILL.md   instructions for Claude, then the catalog of signs with fixes
             and a snapshot of the guide's sections
```

## Install

**Claude Code:** copy the folder into your skills directory.

```bash
git clone https://github.com/teclas-gif/remove-ai-writing-signs.git
mkdir -p ~/.claude/skills
cp -r remove-ai-writing-signs/skills/remove-ai-writing-signs ~/.claude/skills/
```

For one project only, copy it to `.claude/skills/` inside that project instead.

**Claude.ai or the Claude app:** zip the `remove-ai-writing-signs` folder (the one that contains `SKILL.md`) and upload it under Settings, Capabilities, Skills.

## Keeping it current

You decide how often your copy checks Wikipedia for new signs. The first time you use the skill, Claude asks whether you want automatic checks weekly, monthly, quarterly or never, and sets up a scheduled task for the interval you pick. You can also ask at any time: "check the Wikipedia guide for new AI signs".

The catalog records the date it was last compared with Wikipedia (see "Guide snapshot" at the bottom of `SKILL.md`). Updates to this repository arrive as pull requests titled "Update AI writing signs from Wikipedia (date)". Pull the repo again to get them.

## Credit and license

The list of signs is adapted from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) by the editors of WikiProject AI Cleanup, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This repository is shared under the same license.

The guide itself warns that these are observations, not proof: humans use many of these patterns too, and AI detectors and human judges both make mistakes.
