# Status badges

- Applies to: status columns, tags that show state, order and invoice lists, dashboards

## Rules

Problem: badges that share one style can't be told apart at a glance, and badges that are too strong hide the item they describe.

1. **Four meanings, four colors:** success, warning, danger and neutral. Map every status to one of them instead of adding a new color.
2. **Tint, don't fill:** use the color at 12% opacity for the background, with a light shade of the same color for the text.
3. **An icon for each status:** color alone isn't enough. For example, use a check, a clock and a cross.
4. **Name the state, not the action:** write "Failed" in the badge, and put "Retry" in a separate button beside it.
5. **Keep it small:** 22px high with 12px text, so the item's name stays the strongest part of the row.

| Meaning | Example statuses | Color | Icon |
|---|---|---|---|
| Success | Active, Paid | Green or teal | Check |
| Warning | Pending | Amber | Clock |
| Danger | Failed | Red | Cross |
| Neutral | Draft | Gray | None, or a simple outline |

| Part | Mistake | Fix |
|---|---|---|
| Background | Solid teal | Teal at 12%, text in a light teal such as `teal-300` |
| A new status, such as "Review" | A fifth color | Reuse warning or neutral |
| Label | "Pay" or "Retry" | "Paid" or "Failed" |
| Row | Badge as loud as the name | Name at 14px or more and bolder, badge at 12px |

## How this fits with other topics

- For dense card grids where most items are fine, a dot and one word is quieter. See [overview-cards.md](overview-cards.md).
- For table rows and row height, see [table-density.md](table-density.md). A 22px badge fits the 32px Dense row.
- Icons should come from the same set as the rest of the product. See [icons.md](icons.md).
- Amber for public links in [share-dialogs.md](share-dialogs.md) uses the same warning meaning.

## Implementation notes

- The light text shade is for dark mode. In light mode, use a dark shade on the tint, such as `teal-800`.
- Check the text against the tinted background as it appears on the page. It needs 4.5:1.
- Keep one shared map from status to meaning, label and icon, so every screen matches.
- Use a set word for each status, in sentence case. Give unknown statuses the neutral style instead of hiding them.
- Badges aren't interactive: no hover effect, pointer cursor or focus. If it must open something, build a button that looks like one.
- The visible word already describes the status, so hide the icon from screen readers. Announce live changes with `role="status"`.
- Set 22px as a minimum height, so the badge can grow with larger text, and stop short labels from wrapping.

## Checklist

- [ ] Four status colors at most, each with one meaning
- [ ] Tinted backgrounds with readable text in light and dark mode
- [ ] Every status can be told apart without color
- [ ] Labels name a state, and actions are separate buttons
- [ ] The item name stands out more than its badge
