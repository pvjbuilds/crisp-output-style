# CRISP: a Claude Code output style for replies you can act on after one read

**CRISP** is an output style for [Claude Code](https://docs.claude.com/en/docs/claude-code/output-styles)
that changes how Claude writes its replies, not how it codes. It is for people who
read every reply before acting and want the answer, the state and the next move on
screen at once, without walls of text or arrows on every line.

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

## Install

1. Download [`output-styles/crisp.md`](output-styles/crisp.md).
2. Put it in your Claude Code output-styles folder:
   - macOS / Linux: `~/.claude/output-styles/crisp.md`
   - Windows: `%USERPROFILE%\.claude\output-styles\crisp.md`
3. Select **CRISP**: in the desktop app, Settings → Claude Code → Output style; in the CLI,
   `/config` → Output style.
4. Start a new session. A style applies from the next session.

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

### Can I use it with other AI tools?

The file is plain Markdown with a short header. Any tool that accepts a system prompt or
custom instructions can use the body as-is.

## License

MIT. See [LICENSE](LICENSE).

## Keywords

Claude Code output style, custom output style, answer-first replies, concise AI responses,
readable AI output, bottom line up front, structured AI replies, Claude Code customization,
less wall of text, AI response formatting, decision tables, status updates.
