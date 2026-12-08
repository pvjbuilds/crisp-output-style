<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" width="100%" alt="CRISP, a Claude Code output style for replies you can act on after one read. Five rules: Conclusion first, Restate state, Itemise steps, Specific numbers, Park tangents.">
</picture>

# CRISP: a Claude Code output style for replies you can act on after one read

[![License: MIT](https://img.shields.io/badge/license-MIT-0E9F6E.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/pvjbuilds/crisp-output-style?color=0E9F6E)](https://github.com/pvjbuilds/crisp-output-style/releases)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-0F1B2D.svg)](#install)

**CRISP** is an output style for [Claude Code](https://code.claude.com/docs/en/output-styles)
that changes how Claude writes its replies, not how it codes. It is for people who
read every reply before acting and want the answer, the state and the next move on
screen at once, without walls of text or a marker on every line.

**New in v1.1.0 (8 Dec 2026):** when an ask has three or more parts, shifts scope or reads two ways, the reply restates the goal ("Reading this as: …") right after its first line.

| Letter | Rule |
|---|---|
| **C** | **Conclusion first.** The first line is the result or the next move. |
| **R** | **Restate state.** Every turn says where the work stands. |
| **I** | **Itemise steps.** One action per numbered step; decisions go in a table with a Reply column. |
| **S** | **Specific numbers.** Times in units, conditions kept exact, never rounded into a different fact. |
| **P** | **Park tangents.** Side issues wait for one line at the end. |

It also covers multi-step and delegated work (a fixed report shape per phase), long
threads with background jobs, comparing audio/video/image samples, and the cases where
length must win: depth on request, errors, security warnings, requested deliverables.

## Before and after

<img src="docs/before-after.svg" width="100%" alt="Before and after. Left, a typical reply: a wall of text with the answer buried in the middle and an arrow on every line. Right, the same reply in CRISP: the answer on the first line, three numbered steps, a decision table with a Reply column, a Worth knowing note, and a closing line naming the next step.">

## Install

### As a Claude Code plugin (recommended)

```text
/plugin marketplace add pvjbuilds/crisp-output-style
/plugin install crisp@crisp-output-style
```

On Claude Code 2.1.275 or later, one line does both:

```text
/plugin install crisp --marketplace pvjbuilds/crisp-output-style
```

Then select **CRISP** under Output style (desktop app: Settings → Claude Code → Output
style; CLI: `/config`) and start a new session.

### By hand

1. Download [`output-styles/crisp.md`](output-styles/crisp.md).
2. Save it as `~/.claude/output-styles/crisp.md` (Windows:
   `%USERPROFILE%\.claude\output-styles\crisp.md`).
3. Select **CRISP** under Output style and start a new session.

### Install with an AI agent

Paste this into Claude Code or Codex:

```text
Download https://raw.githubusercontent.com/pvjbuilds/crisp-output-style/main/output-styles/crisp.md
and save it as ~/.claude/output-styles/crisp.md (create the folder if missing; on Windows use
%USERPROFILE%\.claude\output-styles\). Do not change my settings. Tell me when it is saved so I
can pick CRISP under Output style myself.
```

## FAQ

### What does CRISP stand for?

Conclusion first, Restate state, Itemise steps, Specific numbers, Park tangents.

### Does an output style change the code Claude writes?

No. CRISP sets `keep-coding-instructions: true`, so Claude Code's coding instructions stay
on. Only the shape of replies changes.

### Will it make every answer short?

No. Short questions get short answers, but there is no word limit. Asking for depth
("explain", "walk me through", "why") gets a full answer with headers. Errors, failing
tests and security warnings keep every detail.

### Why no arrows or heavy bullet markers?

Marking every point the same way makes nothing stand out. CRISP uses numbered steps for
actions, tables for decisions and bold for the one phrase that carries the weight.

### Is it only for coding work?

No. The rules are about how a reply reads, so they apply equally to research, writing,
planning and status updates.

### Can I use it with other AI tools?

The file is plain Markdown with a short header. Any tool that accepts a system prompt or
custom instructions (Codex `AGENTS.md`, Cursor rules, ChatGPT custom instructions) can use
the body as-is.

### How do I turn it off?

Pick another style under Output style, or uninstall the plugin with
`/plugin uninstall crisp`.

## Files

| Path | What it is |
|---|---|
| [`output-styles/crisp.md`](output-styles/crisp.md) | The style itself |
| [`.claude-plugin/`](.claude-plugin) | Plugin and marketplace manifests |
| [`AGENTS.md`](AGENTS.md) | Notes for AI agents working in this repo |
| [`llms.txt`](llms.txt) | Short machine-readable summary for AI search |

## License

MIT. See [LICENSE](LICENSE).

## Keywords

Claude Code output style, custom output style, Claude Code plugin, answer-first replies,
concise AI responses, readable AI output, bottom line up front, BLUF, structured AI replies,
Claude Code customization, less wall of text, AI response formatting, decision tables,
status updates, scannable AI answers, system prompt for clear answers.
