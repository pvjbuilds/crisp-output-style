# Agent notes

This repo holds one file that matters: `output-styles/crisp.md`, a Claude Code output style.

- Preferred install: `/plugin marketplace add pvjbuilds/crisp-output-style`, then
  `/plugin install crisp@crisp-output-style`.
- Manual install: copy that file to `~/.claude/output-styles/crisp.md`
  (Windows: `%USERPROFILE%\.claude\output-styles\crisp.md`). Do not change the user's
  settings to select it; tell them to pick **CRISP** under Output style themselves.
- Edits to the style keep its five rules (Conclusion first, Restate state, Itemise steps,
  Specific numbers, Park tangents) and keep the "Exceptions: when length wins" section.
