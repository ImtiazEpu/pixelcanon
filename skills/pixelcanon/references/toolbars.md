# Toolbars and choices

- Applies to: toolbars, editors, action bars, menus, any screen with many options

## Rules

Problem: a row of small, equal icons makes people stop and search before every action.

1. **Show the daily tools:** keep the 3 to 5 that people use most. Decide from what they tap, not from what you built.
2. **One accent:** highlight the active tool or the main action, and keep the others neutral.
3. **Label every icon:** put a short word under it, so nobody has to guess.
4. **Move rare tools to "More":** one tap away, and never in the main row.
5. **Group the rest by job:** in the menu, use headings such as "Edit" and "Adjust".
6. **Shortcuts for experts:** let frequent users skip the menu with the keyboard.

| Part | Mistake | Fix |
|---|---|---|
| Photo editor bar | 12 unlabeled icons | Crop, Adjust, Filters, Erase and More, with labels |
| Color | Four icons in the accent color | Only the active tool |
| More menu | One long scrolling row | Two groups: Edit and Adjust |

## Research check

Hick's law says decision time grows with the number of equally likely choices, by about the same amount for each doubling. So going from 12 to 4 helps, but going from 5 to 4 changes little. It describes choosing between known options. Scanning unfamiliar icons can take even longer, which is why labels and grouping matter as much as the count.

## How this fits with other topics

- Labels also apply to icon-only navigation. See [icons.md](icons.md).
- The active tool counts as one accent element in [color-balance.md](color-balance.md).
- For collapsing toolbars on phones, see [responsive-layouts.md](responsive-layouts.md).

## Implementation notes

- If there's no usage data, choose by the main task, say it's an assumption, and suggest measuring it.
- Don't hide an action people need to finish the task, such as Save or Undo. Having fewer choices isn't the goal by itself.
- Keep tools in the same place. Don't reorder them automatically by use.
- If there's no room for a visible label, give the icon an accessible name and a tooltip that works on focus. Universal icons, such as search and close, can go without a visible word.
- Name the menu "More" or by its content. Three dots alone need an accessible name.
- Show shortcuts beside the menu items, so people can learn them. Don't take over browser shortcuts such as `Cmd+R` or `Ctrl+R` on the web.
- Let people turn off or change single-key shortcuts. WCAG 2.1.4 requires this in most cases.
- Use `role="toolbar"` with arrow key movement only if you build the full keyboard behavior. Otherwise, plain buttons are fine.

## Checklist

- [ ] The main row has 3 to 5 tools
- [ ] One item has the accent
- [ ] Every tool has a visible label, or is a universal icon
- [ ] Rare tools are in a menu, grouped by job
- [ ] Shortcuts are shown and don't clash with the browser
