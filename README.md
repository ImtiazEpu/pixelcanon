# PixelCanon

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Exact UI rules for Claude Code.**

PixelCanon is a [Claude Code](https://claude.com/claude-code) skill that gives Claude concrete UI design rules, with exact values, while it builds or reviews your interface.

"Make it look clean" is hard to act on. "Put the label 8px from its own field and 24px from the field above" is not. Each topic here is a short set of rules like that, plus notes and a checklist.

## Contents

- [Topics](#topics)
- [Install](#install)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Update and uninstall](#update-and-uninstall)
- [Contributing](#contributing)
- [License](#license)

## Topics

| Topic | Covers |
|---|---|
| [User avatars](references/avatars.md) | Fallback initials, shapes, stacks, status dots, sizes |
| [Shadows and elevation](references/shadows.md) | Light direction, shadow levels, opacity |
| [Content layout](references/content-layout.md) | F-pattern scanning, headings, key message placement |
| [White space and grouping](references/form-spacing.md) | Labels, section headings, captions, form buttons |
| [Alignment](references/alignment.md) | Left edges, 8px grid, table columns |
| [Toast notifications](references/toasts.md) | Duration, position, stacking, Undo, accessibility |
| [Dark mode depth](references/dark-mode-depth.md) | Surface levels (incomplete, help welcome) |
| [Empty space and focus](references/empty-space.md) | Density, emphasis, line length |
| [Borders and dividers](references/borders.md) | When to use lines, opacity, insets, inputs |

## Install

For all your projects, on macOS, Linux, WSL or Git Bash:

```bash
git clone https://github.com/ImtiazEpu/pixelcanon.git ~/.claude/skills/pixelcanon
```

Then run `/skills` in Claude Code to check that `pixelcanon` is listed.

The [installation guide](docs/installation.md) covers Windows, single projects, teams, installing without Git, the Claude app and troubleshooting.

## Usage

Claude Code can load the skill by itself when you work on UI. You can also call it directly:

```text
/pixelcanon review the settings page and list what to fix
/pixelcanon build a toast component for this project
/pixelcanon check our forms for spacing and alignment problems
```

A review lists each issue with its location, the rule, the current value and a suggested value. It doesn't change code unless you ask.

The [usage guide](docs/usage.md) has more prompts, and shows how to combine the skill with your own design system.

## How it works

```text
pixelcanon/
├── SKILL.md              Entry point: when to use the skill, topic index, quick values
├── references/           One file per topic, read only when the task needs it
├── docs/
│   ├── installation.md   Install, update, uninstall, troubleshoot
│   ├── usage.md          Example prompts and settings
│   └── topic-template.md Starting point for a new topic
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md
└── LICENSE
```

The rules are defaults, not laws. The skill tells Claude to follow this order when they conflict:

1. Your request
2. Your project's own design system
3. Accessibility requirements
4. These references

If a project style would make the UI unusable for some people, accessibility comes first and Claude says so.

## Update and uninstall

```bash
# Update
git -C ~/.claude/skills/pixelcanon pull

# Uninstall
rm -rf ~/.claude/skills/pixelcanon
```

## Contributing

New topics and corrections are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it explains what makes a good rule and how to submit one. By taking part, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE) © 2026 Imtiaz Epu.

PixelCanon is an independent project and is not affiliated with Anthropic.
