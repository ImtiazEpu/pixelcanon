# Tables on phones

- Applies to: data tables in narrow spaces, such as phones, side panels and widgets

## Rules

Problem: six columns on a phone need tiny text or sideways scrolling, and the first columns aren't always the useful ones.

1. **Rank by use, not position:** keep what identifies the row, its main value and its state. For invoices, that's customer, amount and status.
2. **Two lines per row:** name on the left and amount on the right, with status and date below.
3. **One place for the amount:** always on the right edge, so it still reads as a column.
4. **Label what's unclear:** write "Due Mar 24". An amount in dollars needs no label.
5. **Hidden isn't deleted:** open the rest in place, or in a sheet. Don't send people to a new page for two more values.
6. **The table decides when to change:** use a container query, so the same table also works in a narrow panel.

```css
.table-wrap { container-type: inline-size; }

@container (max-width: 700px) {
  /* switch to two-line rows */
}
```

| Part | Mistake | Fix |
|---|---|---|
| Columns | The first four, cut at the edge | Customer, amount, status |
| Date | "Mar 24" | "Due Mar 24" |
| Details | Missing on phones | Tap to open them in place |
| Breakpoint | `@media (max-width: 768px)` | `@container (max-width: 700px)` |

## How this fits with other topics

- For the full table, see [data-tables.md](data-tables.md). For sheets, see [sheets-dialogs.md](sheets-dialogs.md).
- [responsive-layouts.md](responsive-layouts.md) gives about 640px as a page width. Prefer the table's own width, and choose the number where your columns stop fitting.

## Implementation notes

- Use one set of data for both layouts. If you render two versions, hide the unused one from screen readers too.
- Changing `display` on table elements can remove their meaning for screen readers. Add the roles back, or use a list for the narrow version.
- Sorting has no headers here, so add a "Sort" button that names the current order. Keep filters and search as well.
- Make rows at least 44px high, and use a button with `aria-expanded` to open details.
- Put the one or two most common actions in the opened row, and the rest in a menu.
- For tables where people compare many columns, such as schedules or price lists, scrolling sideways in the table's own box can be better. Fix the first column and show that there's more.
- Container size queries work in Chrome and Edge 105 or later, Safari 16 and Firefox 110.
- Test with the longest name and the largest amount at 320px.

## Checklist

- [ ] Each row shows identity, value and state
- [ ] Amounts line up on the right
- [ ] Unclear values have labels
- [ ] Everything hidden can be opened in place
- [ ] The change depends on the table's width
