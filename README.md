# Humanize AI text

A Claude skill that rewrites your writing so it no longer shows the signs of AI writing listed in Wikipedia's guide [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WP:AISIGNS), and that can check the guide for new signs and update itself.

## What it does

- **Rewrite:** give Claude a draft and ask it to "remove the AI signs", "make this sound human" or "de-AI this". It finds each sign (puffed-up significance, AI vocabulary, rule of three, "not just X but Y", vague "associated with", hedging disclaimers, leftover chatbot lines, placeholders, Markdown debris, tracking parameters in links and more), fixes the underlying problem rather than swapping words, and tells you what it changed.
- **Documents:** point it at a Word, PowerPoint, Excel, PDF or OpenDocument file, or a Google Doc, Slides or Sheet (with the Google connector). It reads everything (tables, footnotes, comments, speaker notes), says where each sign is, and writes a "-humanized" copy that keeps your formatting, using tracked changes or suggestions where possible. The original is never overwritten unless you ask.
- **Check only, with a Human score:** ask "does this sound like AI?" or "score this" to get a **Human score from 0 to 10, where 10 means the text reads fully human** and 0 means it is full of AI signs. You also get the text with each sign highlighted and the top three fixes. The score counts patterns; it is never presented as proof of who wrote the text.
- **Keep my voice:** share one to three samples of your own writing and the rewrite matches your sentence length, punctuation habits, formality and regional Spanish.
- **Tone presets:** email, LinkedIn or social post, report, academic. Each knows what's normal in that genre and which extra clichés to cut.
- **Batch mode:** point it at a folder. It lists the files, asks before big jobs, writes copies into a `humanized` subfolder, and gives you a summary table.
- **Shareable report:** a before/after report with the Human score before and after, a change table, open questions and a fairness note, for a team, a client or a class.
- **Update:** ask it to "check the Wikipedia guide for new AI signs". It compares the live guide with its catalog, adds new signs, and opens a pull request here (or proposes the change to your saved skill).

**Languages:** English, plus Spanish (español). The structural signs (puffed-up significance, rule of three, chatbot lines, disclaimers and so on) work in any language; the word lists are per language and need a source. Contributions for other languages are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

It also avoids the tells that over-correcting creates, such as stripping every dash until the text has nothing but commas and periods.

## Example prompts

| You want | Say something like |
|---|---|
| Rewrite pasted text | "Remove the AI signs from this: ..." |
| A score without changes | "Does this sound like AI? Score it." |
| Your own voice | "Rewrite this in my voice. Here are two emails I wrote: ..." |
| A tone preset | "Fix this LinkedIn post" / "Clean up this academic abstract" |
| A file | "Humanize report.docx" / "Check the speaker notes in deck.pptx" |
| A Google file | "Check my Google Doc 'Q3 plan' and suggest edits" |
| A whole folder | "Check every file in my Proposals folder, score only" |
| A report to share | "Make a before/after report I can send to my team" |
| An update | "Check the Wikipedia guide for new AI signs" |

En español funciona igual: *"Quita las señales de IA de este texto"*, *"¿Esto suena a IA? Dale una puntuación"*, *"Revisa todos los archivos de esta carpeta"*.

## What you need

- Any Claude app or Claude Code with skills turned on.
- **Office files and PDFs:** attach the file, or give a path when Claude can reach your files (Claude Code, or a connected folder). Claude's built-in document skills (docx, pptx, xlsx, pdf) handle the file work.
- **Google Docs, Slides and Sheets:** the Google Drive or Google Docs connector. Without it, download the file as .docx/.pptx/.xlsx and attach it.
- **Batch mode:** access to the folder (a local folder in Claude Code or a connected folder, or a Google Drive folder through the connector).
- **Automatic update checks:** scheduled tasks in your Claude app. Without them, ask for a check by hand.

## Files

```
skills/remove-ai-writing-signs/
  SKILL.md   instructions for Claude (rewrite, check-only score, voice,
             tone presets, documents, batch mode, report, updates), then
             the catalog of signs with fixes, the Spanish section and a
             snapshot of the guide's sections
CHANGELOG.md   what changed in each version
```

## Install

**Claude Code:** copy the folder into your skills directory.

```bash
git clone https://github.com/teclas-gif/humanize-ai-text.git
mkdir -p ~/.claude/skills
cp -r humanize-ai-text/skills/remove-ai-writing-signs ~/.claude/skills/
```

For one project only, copy it to `.claude/skills/` inside that project instead.

**Claude.ai or the Claude app:** zip the `remove-ai-writing-signs` folder (the one that contains `SKILL.md`) and upload it under Settings, Capabilities, Skills.

## Keeping it current

You decide how often your copy checks Wikipedia for new signs. The first time you use the skill, Claude asks whether you want automatic checks weekly, monthly, quarterly or never, and sets up a scheduled task for the interval you pick. You can also ask at any time: "check the Wikipedia guide for new AI signs".

The catalog records the date it was last compared with Wikipedia (see "Guide snapshot" at the bottom of `SKILL.md`). Updates to this repository arrive as pull requests titled "Update AI writing signs from Wikipedia (date)". Pull the repo again to get them.

## Contributing

Contributions are welcome: new signs from the Wikipedia guide, better fixes, reports of bad rewrites, and docs. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

- Found a problem or a missing sign? [Open an issue](https://github.com/teclas-gif/humanize-ai-text/issues/new/choose).
- Want to change the skill? Fork the repo, make your change on a branch, and open a pull request.

## Forking and making your own version

You're free to fork this repo and adapt the skill: change the tone rules, add signs for your field, translate it, or bundle it with other skills. If you share your version:

- Keep the credit to Wikipedia and to this repository.
- Release your changes under CC BY-SA 4.0 (the "share alike" part of the license).
- Say what you changed, for example in your README.
- Give your skill a different name if it behaves differently, so people don't confuse the two.

## License

This project is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](LICENSE). The catalog of signs is adapted from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), written by Wikipedia contributors (WikiProject AI Cleanup) and published under the same license.

You may copy, share and change this work, including for commercial use, as long as you:

- **Give credit**: name this repository and Wikipedia's "Signs of AI writing" page, link to the license, and say if you made changes. For example: *"Based on humanize-ai-text by teclas-gif (https://github.com/teclas-gif/humanize-ai-text) and Wikipedia:Signs of AI writing, CC BY-SA 4.0."*
- **Share alike**: release what you build from it under CC BY-SA 4.0 too.

This is a summary, not legal advice; the [license text](https://creativecommons.org/licenses/by-sa/4.0/legalcode) is what counts.

## A note on fairness

The Wikipedia guide itself warns that these are observations, not proof. People use many of these patterns too, and both AI detectors and human judges make mistakes. Use this skill to improve your own writing, not to accuse someone else of using AI.
