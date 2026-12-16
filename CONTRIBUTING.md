# Contributing

Thanks for helping keep this skill useful. Most contributions fall into one of these:

- **A new sign** that Wikipedia's guide has added, or a new word in one of its "Words to watch" lists.
- **A false positive**: the skill "fixed" something that was fine, or made the text worse.
- **A missed sign**: AI-sounding text that the skill left alone.
- **A better fix**: clearer instructions for how to rewrite a sign.
- **Another language**: a word list and local patterns for a language other than English or Spanish. Add it under "Other languages" in the same format as the Spanish section, with a source for every word list (a Wikipedia guide in that language, or research). Don't just translate the English list.
- **A tone preset**: a new genre (for example cover letters, product descriptions, school essays) with what is normal in it and which clichés to cut. Presets are style guidance, so say what they're based on.
- **Document handling**: a file type or a part of a file the skill misses (for example text in a format it doesn't read yet).
- **Docs**: install steps for another tool, typo fixes, translations of the README.

## Before you start

- Check the [open issues](https://github.com/teclas-gif/humanize-ai-text/issues) and pull requests so you don't duplicate work.
- For anything bigger than a small fix, open an issue first and describe what you want to change.

## How to make a change

1. Fork the repository (the **Fork** button at the top of the GitHub page).
2. Create a branch with a short descriptive name, for example `add-sign-hedging-2027` or `fix-rule-of-three-wording`.
3. Edit `skills/remove-ai-writing-signs/SKILL.md`.
4. Test it (see below).
5. Open a pull request against `main` and fill in the template.

## Rules for the catalog

The catalog follows [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). To keep it trustworthy:

- **Every sign needs a source.** Link the section of the Wikipedia guide it comes from. If you want to add a sign the guide doesn't list, link published research or a reputable write-up, and say so clearly in the pull request.
- **Keep the entry format:** name, what it looks like, words to watch, how to fix it. Add the **[W]** tag if it mostly matters on Wikipedia and **[Old]** if it belongs to older models.
- **Write in your own words.** Summarize the guide; do not paste long passages or its example quotes.
- **Fixes must not invent facts.** A fix can cut, simplify or flag. It must never tell Claude to make up a source, name, date or quote.
- **Watch for new tells.** If your fix would make text uniform in a new way (every dash removed, every sentence the same length), say how it avoids that.
- **Update the "Guide snapshot"** at the bottom of the file when you sync with a newer version of the guide: the date and the list of sections.

## Testing a change

There's no automated test suite. Before opening a pull request:

1. Install your version of the skill (see the README).
2. Run it on at least two short samples: one written by a chatbot and one written by a person.
3. Check that the chatbot sample loses the signs and that the human sample isn't damaged or flattened.
4. If you changed check-only mode, the presets or document handling, also test that part: score a sample, use the preset on a matching text, or run it on a small file and check that the formatting survived and the original was not overwritten.
5. Paste a short before/after in the pull request. Don't include private or copyrighted text you don't have the right to share.

## Commit messages

Use a short summary line in plain words ("Add 2027 vocabulary list", "Clarify fix for vague attributions"), then details in the body if needed.

## License of contributions

This project is licensed under [CC BY-SA 4.0](LICENSE), because its catalog is adapted from Wikipedia. By submitting a contribution you agree that it is released under the same license.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
