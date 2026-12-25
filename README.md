![PixelCanon: a pixel cannon firing one square pixel](assets/banner.svg)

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
| [Design tokens](skills/pixelcanon/references/design-tokens.md) | Color roles, starter set, nested radius, light and dark themes |
| [User avatars](skills/pixelcanon/references/avatars.md) | Fallback initials, shapes, stacks, status dots, sizes |
| [Icons](skills/pixelcanon/references/icons.md) | One set, stroke and text weight, comparing five free libraries |
| [Buttons](skills/pixelcanon/references/buttons.md) | Tap area, labels, one primary, loading, focus and disabled states |
| [Toolbars and choices](skills/pixelcanon/references/toolbars.md) | How many tools, labels, More menus, shortcuts |
| [Shadows and elevation](skills/pixelcanon/references/shadows.md) | Light direction, two layers, tint, shadow levels |
| [Content layout](skills/pixelcanon/references/content-layout.md) | F-pattern scanning, headings, key message placement |
| [Font choice](skills/pixelcanon/references/font-choice.md) | A font that fits the product, loading it, one family |
| [Type scale](skills/pixelcanon/references/type-scale.md) | One ratio, five sizes, line height, two weights |
| [Readable text](skills/pixelcanon/references/readable-text.md) | Line length, line height, alignment, mobile margins |
| [Spacing scale](skills/pixelcanon/references/spacing-scale.md) | One scale, three gaps per screen, grid check |
| [White space and grouping](skills/pixelcanon/references/form-spacing.md) | Labels, section headings, captions, form buttons |
| [Text inputs](skills/pixelcanon/references/text-inputs.md) | Labels, size, focus ring, borders, errors, keyboards |
| [Alignment](skills/pixelcanon/references/alignment.md) | Left edges, 8px grid, table columns |
| [Visual balance](skills/pixelcanon/references/visual-balance.md) | Visual weight, accents as counterweights, fold test |
| [Color balance](skills/pixelcanon/references/color-balance.md) | 60/30/10, accent count, tinted grays, blur test |
| [Color contrast](skills/pixelcanon/references/color-contrast.md) | Ratios for text, icons, placeholders and text on images |
| [Gradients](skills/pixelcanon/references/gradients.md) | Vivid blends, middle stops, grain, text on gradients |
| [Loading skeletons](skills/pixelcanon/references/skeletons.md) | Matching shapes, shimmer, zero layout shift, skeleton or spinner |
| [Money screens](skills/pixelcanon/references/money-screens.md) | Balances, signed transactions, review step, transfer status |
| [Free UI fonts](skills/pixelcanon/references/ui-fonts.md) | Five free fonts compared, tabular numbers, licenses |
| [Billing pages](skills/pixelcanon/references/billing-pages.md) | Next charge first, expiring cards, invoices, plan changes, canceling |
| [Blank pages and editors](skills/pixelcanon/references/blank-pages.md) | Cursor in the title, hints, hidden actions, starting points |
| [Search and filters](skills/pixelcanon/references/search-flows.md) | Full-screen search, steps, live counts, map and list switch |
| [First run and onboarding](skills/pixelcanon/references/first-run.md) | One question, started checklist, single tips, skip and resume |
| [Permission prompts](skills/pixelcanon/references/permission-prompts.md) | Timing, wording, denied state, one request at a time |
| [Charts](skills/pixelcanon/references/charts.md) | Zero baseline, one accent, direct labels, notes on spikes |
| [Tree views](skills/pixelcanon/references/tree-views.md) | Indent, guide lines, keyboard, loading, drag and drop |
| [Prompt inputs](skills/pixelcanon/references/prompt-inputs.md) | AI chat box states, growing field, uploads, Send and Stop |
| [Checkout](skills/pixelcanon/references/checkout.md) | Visible total, card brand, error timing, wallets first, one column |
| [Voice messages](skills/pixelcanon/references/voice-messages.md) | Recording feedback, cancel line, lock, silence, playback |
| [Command palettes](skills/pixelcanon/references/command-palettes.md) | Saved results first, action bar, action list, background blur |
| [Selection controls](skills/pixelcanon/references/selection-controls.md) | Switch, checkbox, radio, dropdown or segmented control |
| [Sheets, dialogs and drawers](skills/pixelcanon/references/sheets-dialogs.md) | Which container to use, sheet heights, drawer width, no stacking |
| [View transitions](skills/pixelcanon/references/view-transitions.md) | Shared names, unique rows, theme spread, page to page |
| [Success states](skills/pixelcanon/references/success-states.md) | What happened, next step, stakes, open steps, celebration |
| [Kanban boards](skills/pixelcanon/references/kanban-boards.md) | Lifted card, placeholder, limits, collapsed columns, rows |
| [Cards](skills/pixelcanon/references/cards.md) | When to use a card, style by background, one action, image ratio |
| [Pricing pages](skills/pixelcanon/references/pricing-pages.md) | One highlighted plan, differences only, savings in money |
| [Calendars](skills/pixelcanon/references/calendars.md) | Opens at now, stripes, overlaps, duration, all-day row |
| [Chat threads](skills/pixelcanon/references/chat-threads.md) | Grouping, dates, sending, scrolling, typing |
| [Landing pages](skills/pixelcanon/references/landing-pages.md) | Outcome headline, real product, one action, real proof |
| [Dense tools](skills/pixelcanon/references/dense-tools.md) | Small rows, lines, one color, fast response, alignment |
| [Dashboards](skills/pixelcanon/references/dashboards.md) | One main figure, flat accent, useful titles, clear changes |
| [Data tables](skills/pixelcanon/references/data-tables.md) | Alignment, fixed context, empty cells, long text, row actions |
| [Tables on phones](skills/pixelcanon/references/tables-on-phones.md) | Ranked columns, two-line rows, labels, container queries |
| [Corner radius](skills/pixelcanon/references/corner-radius.md) | Scale, nested corners, pills, edges, rings, images |
| [Notification badges](skills/pixelcanon/references/notification-badges.md) | 99+ cap, fixed corner, one signal, clearing, what gets a badge |
| [Number formatting](skills/pixelcanon/references/number-formatting.md) | Equal-width digits, short and exact values, times, currency |
| [Submit once](skills/pixelcanon/references/submit-once.md) | Double taps, idempotency keys, clear results, no timers |
| [Copy buttons](skills/pixelcanon/references/copy-buttons.md) | Honest confirmation, reset, raw value, announcement, failure |
| [Scroll position](skills/pixelcanon/references/scroll-position.md) | Back to the same place, fixed headers, section links, endless lists |
| [Resizable panels](skills/pixelcanon/references/resizable-panels.md) | Grab area, limits, snapping shut, steady dragging, saved width |
| [Pull to refresh](skills/pixelcanon/references/pull-to-refresh.md) | Clear distance, resistance, one indicator, live list |
| [Bulk actions](skills/pixelcanon/references/bulk-actions.md) | Three-state header box, exact numbers, selection across pages, undo |
| [Disabled buttons](skills/pixelcanon/references/disabled-buttons.md) | Enabled with an explanation, focus on the problem, busy state |
| [Hover and touch](skills/pixelcanon/references/hover-and-touch.md) | Hover queries, visible main action, extras on touch, target size |
| [Long content](skills/pixelcanon/references/long-content.md) | Shrinking text, cutting the middle, equal-width digits, breaking links |
| [Settings pages](skills/pixelcanon/references/settings-pages.md) | Two ways to save, groups, search, resets, dangerous actions |
| [Autosave](skills/pixelcanon/references/autosave.md) | Saving after a pause, honest status, offline edits, conflicts, leaving |
| [Inline editing](skills/pixelcanon/references/inline-editing.md) | Visible hint, no movement, Enter and Escape, failed saves |
| [Destructive actions](skills/pixelcanon/references/destructive-actions.md) | Undo, named buttons, placement, red, waiting time |
| [Toast notifications](skills/pixelcanon/references/toasts.md) | Duration, position, stacking, Undo, accessibility |
| [Instant feedback](skills/pixelcanon/references/instant-feedback.md) | Updating before the server replies, pending items, retries, rollback |
| [Dark mode](skills/pixelcanon/references/dark-mode-depth.md) | Surfaces, text levels, calmer accents, lines, images |
| [Screen states](skills/pixelcanon/references/screen-states.md) | Loading, empty, error, partial, no access |
| [Responsive layouts](skills/pixelcanon/references/responsive-layouts.md) | 320px, touch targets, tables and menus on phones |
| [Empty space and focus](skills/pixelcanon/references/empty-space.md) | Density, emphasis, line length |
| [Borders and dividers](skills/pixelcanon/references/borders.md) | When to use lines, opacity, insets, inputs |
| [Overview cards](skills/pixelcanon/references/overview-cards.md) | Quiet status, latest change, one menu, monospace for copyable text |
| [Status badges](skills/pixelcanon/references/status-badges.md) | Four meanings, tints, icons, labels, size |
| [Table density](skills/pixelcanon/references/table-density.md) | Row height, padding and font presets, saved choices, touch defaults |
| [Share dialogs](skills/pixelcanon/references/share-dialogs.md) | Roles, pending invites, copy link, public access warnings |
| [Team members pages](skills/pixelcanon/references/team-members.md) | Invites, seats, roles, inactive members, last owner |
| [Clear differences](skills/pixelcanon/references/clear-differences.md) | Type, spacing and gray scales without near-duplicates |

## Install

Choose one of the two options. You don't need both.

### Option 1: Plugin marketplace (recommended)

Run these inside Claude Code:

```text
/plugin marketplace add imtiazepu/pixelcanon
/plugin install pixelcanon@pixelcanon
```

Or in one step, with Claude Code 2.1.275 or later:

```text
/plugin install pixelcanon --marketplace imtiazepu/pixelcanon
```

Then run `/reload-plugins`, or start a new session.

### Option 2: Manual install

Clone the repository, then copy the skill folder to where you want it.

**Global**, for all your projects:

```bash
git clone https://github.com/imtiazepu/pixelcanon.git
mkdir -p ~/.claude/skills
cp -r pixelcanon/skills/pixelcanon ~/.claude/skills/
```

**Project**, for one project. Run this from the project root:

```bash
git clone https://github.com/imtiazepu/pixelcanon.git /tmp/pixelcanon
mkdir -p .claude/skills
cp -r /tmp/pixelcanon/skills/pixelcanon .claude/skills/
```

Commit `.claude/skills/pixelcanon` to share it with your team.

The [installation guide](docs/installation.md) covers Windows, updates, removal, the Claude app and troubleshooting.

## Usage

Claude Code can load the rules by itself when you work on UI. For a specific job, use one of the four commands:

| Job | Plugin | Manual install | Changes files? |
|---|---|---|---|
| Find and rank problems | `/pixelcanon:audit` | `/pixelcanon audit` | No |
| Plan and build something new | `/pixelcanon:design` | `/pixelcanon design` | Yes |
| Check a branch before merging | `/pixelcanon:review` | `/pixelcanon review` | No |
| Improve the look, keep the behavior | `/pixelcanon:restyle` | `/pixelcanon restyle` | Yes |

Add what you want to work on:

```text
/pixelcanon:audit src/pages/Settings.tsx
/pixelcanon:design an invoice list with search and filters
/pixelcanon:review
/pixelcanon:restyle the pricing page
```

For anything else, ask in your own words with `/pixelcanon:pixelcanon` (plugin) or `/pixelcanon` (manual install).

The [usage guide](docs/usage.md) has more prompts, and shows how to combine the skill with your own design system.

## How it works

```text
pixelcanon/
├── .claude-plugin/
│   ├── marketplace.json      Lets Claude Code add this repository as a marketplace
│   └── plugin.json           Plugin name, version and details
├── skills/
│   ├── pixelcanon/
│   │   ├── SKILL.md          When to use the skill, workflows, topic index, quick values
│   │   ├── workflows/        Steps for audit, design, review and restyle
│   │   └── references/       One file per topic, read only when needed
│   └── audit/, design/, review/, restyle/
│                             Plugin commands that start each workflow
├── assets/                   Logo, icon and social preview
├── docs/
│   ├── installation.md       Install, update, uninstall, troubleshoot
│   ├── usage.md              Example prompts and settings
│   └── topic-template.md     Starting point for a new topic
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

If you used the plugin marketplace, run these in your terminal:

```bash
# Update
claude plugin marketplace update pixelcanon
claude plugin update pixelcanon@pixelcanon

# Uninstall
claude plugin uninstall pixelcanon@pixelcanon
```

For a manual install, see [Update](docs/installation.md#update) and [Uninstall](docs/installation.md#uninstall).

## Contributing

New topics and corrections are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; it explains what makes a good rule and how to submit one. By taking part, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE) © 2026 Imtiaz Ahmed.

PixelCanon is an independent project and is not affiliated with Anthropic.
