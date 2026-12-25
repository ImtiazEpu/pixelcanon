# Overview cards

- Applies to: project lists, app dashboards, card grids where each card is one item, such as a site, service, repository or client

## Rules

Problem: when every card has a colored background, a chart and a row of icons, 20 cards look like 20 alarms and nothing stands out.

1. **Status is a dot and one word:** "Ready", "Building" or "Error". Don't color the whole card.
2. **Say what changed last:** show the latest change, where it came from and when. Leave out charts that don't help anyone decide.
3. **One solid button per screen:** fill only the main action, such as "Add new". Search, filters and view options stay quiet.
4. **Monospace only for what people copy:** use it for domains, IDs and commit hashes. Names and messages use the normal font.
5. **Actions wait in one menu:** put Visit, View logs and Settings behind one menu button on each card, not a row of icons.

| Part | Mistake | Fix |
|---|---|---|
| Status | Green, yellow and red card backgrounds | A small dot and one word |
| Card content | "12.4k views" with a line chart | "Export invoices as CSV, main, 1h ago" |
| Top bar | Several filled buttons | One filled, the rest outlined or plain |
| Card actions | Four icons on each of 20 cards | One menu button on each card |

## How this fits with other topics

- **Dot or badge:** use a dot and a word when most items are fine and the grid is dense. Use the tinted badge from [status-badges.md](status-badges.md) when status is the main thing people scan for. Pick one per screen.
- The one filled button follows [buttons.md](buttons.md), and the card menu follows [toolbars.md](toolbars.md).
- The monospace font doesn't count as a second family in [font-choice.md](font-choice.md).
- For loading and empty grids, see [skeletons.md](skeletons.md) and [screen-states.md](screen-states.md).

## Implementation notes

- The word is required. A dot alone fails for people who can't tell the colors apart.
- Quiet doesn't mean hidden. Let people sort or filter by status, and put items with errors first or show a count.
- Show a chart when the number is what people come for, as in an analytics or sales dashboard.
- If the menu button appears only on hover, also show it on keyboard focus, and always on touch screens. Give it a name such as "Actions for ledger-api".
- If one action is used far more than the others, make it the card's main link instead of hiding it in the menu.
- When the whole card is a link, don't nest the menu button inside that link. Stretch the title's link over the card and place the menu above it.
- Give copyable text a copy button with a short "Copied" message. Shorten long hashes on screen, but copy the full value.
- Use relative times such as "3h ago", with the exact date in a `<time>` element and a tooltip.
- Cut long names with an ellipsis, and keep the full name available.
- Announce live status changes politely, and only for the item that changed.

## Checklist

- [ ] Every status has a dot and a word, and no card is fully colored
- [ ] Each card shows its latest change and when it happened
- [ ] The screen has one filled button
- [ ] Monospace appears only on text people copy
- [ ] Card actions are in one menu that works by keyboard and touch
