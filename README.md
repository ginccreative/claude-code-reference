# Claude Code · Command Reference

An interactive single-file reference for every Claude Code command, flag, shortcut, and special syntax — with search, category filtering, expandable details, and one-click copy.

**[→ Open index.html locally in your browser](index.html)**

---

## What's included

**138 entries** across 5 categories, sourced from the official Claude Code documentation.

| Category | Count | Description |
|---|---|---|
| **Slash Commands** | 68 | Commands typed inside Claude Code (e.g. `/plan`, `/batch`, `/worktree`) |
| **CLI Sub-commands** | 20 | Shell commands run before launching Claude (e.g. `claude agents`, `claude auth login`) |
| **CLI Flags** | 35 | Startup flags (e.g. `--worktree`, `--permission-mode`, `--bare`, `--bg`) |
| **Keyboard Shortcuts** | 8 | In-session key bindings |
| **Special Syntax & Files** | 7 | `CLAUDE.md`, hooks, MCP servers, `!` prefix, env vars |

Skill-backed commands are tagged **skill** and workflow commands are tagged **workflow** so you can tell at a glance which are built-in vs bundled packages.

---

## Features

- **Startup Modes quick-reference** — 12 common launch patterns at the top of the page (`--worktree`, `--bg`, `--permission-mode plan/auto`, `--bare`, `--tmux`, `--remote`, etc.)
- **Live search** — press `/` to focus, type to filter across name, description, and notes
- **Category filter** — buttons to show only Slash Commands, Sub-commands, CLI Flags, Shortcuts, or Special Syntax
- **Expandable cards** — click any card to reveal usage, example, args, aliases, and notes
- **Copy button** — copies the command name to clipboard with one click

---

## Usage

No build step, no dependencies (except Google Fonts for typography).

```bash
open index.html         # macOS
xdg-open index.html     # Linux
start index.html        # Windows
```

Or just drag `index.html` into a browser tab.

---

## Data source

All entries are sourced from the official Claude Code documentation:
- `code.claude.com/docs/en/cli-reference`
- `code.claude.com/docs/en/commands`

Last updated: **June 2026**
