# Changelog

## 2026-12-16 (later)

- The check-only score is now a **Human score**: 10 means the text reads fully human, 0 means it is full of AI signs. Higher is better, so it's easier to read. Reports and batch summaries use the same scale.

## 2026-12-16

First public version.

- Catalog of signs from Wikipedia's "Signs of AI writing" (snapshot 2026-12-16), each with a fix.
- Rules to avoid creating new signs while fixing old ones (for example, don't strip every dash).
- Update job: compares the live Wikipedia guide with the catalog; each user picks weekly, monthly, quarterly or never.
- Spanish support: sourced word lists, Spanish versions of the structural signs, English calques, Spanish punctuation (the raya).
- Documents: Word, PowerPoint, Excel, PDF, OpenDocument, Google Docs/Slides/Sheets; writes a "-humanized" copy that keeps formatting.
- Check-only mode with a 0 to 10 sign score and highlights.
- Keep my voice: matches the writer's own samples.
- Tone presets: email, LinkedIn/social, report, academic.
- Slides and spreadsheets: speaker notes, alt text, SmartArt, chart titles; never edits text used as a formula key.
- Batch mode for folders.
- Shareable before/after report with a fairness note.
