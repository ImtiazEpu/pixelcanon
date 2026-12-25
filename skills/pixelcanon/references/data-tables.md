# Data tables

- Applies to: invoices, customers, orders and other tables people scan, sort and act on

## Rules

Problem: centered numbers, striped rows and icons on every line make a table harder to read than a spreadsheet.

1. **Numbers right, text left:** headers follow their column. Use equal-width digits.
2. **One faint line between rows:** highlight the row on hover. Use stripes only for very wide tables.
3. **Keep the context on screen:** fix the name column when scrolling sideways and the header when scrolling down.
4. **No unexplained blanks:** show a dash for a missing value. A zero is a zero.
5. **One line per row:** cut long text with an ellipsis, and make the full text available. Never cut a number.
6. **Actions appear for one row:** on hover or focus, and as a menu button on touch.

| Cell | Show |
|---|---|
| Missing | A dash, with "No due date" for screen readers |
| Zero | `$0.00` |
| Loading | A placeholder bar |
| Long name | "Priya Natarajan Con…", full name on hover and focus |
| Long number | All of it. Make the column wider. |

| Part | Mistake | Fix |
|---|---|---|
| Amounts | Centered | Right, with `tabular-nums` |
| Rows | Stripes on a six-column table | One line at 6 to 8% |
| Actions | Edit and delete icons on 50 rows | One set, on the active row |
| Sorting | Arrows on every header | An arrow on the sorted column only |

## How this fits with other topics

- For row height and density, see [table-density.md](table-density.md). For lines, see [borders.md](borders.md).
- For small screens, see [tables-on-phones.md](tables-on-phones.md). For status, see [status-badges.md](status-badges.md).

## Implementation notes

- Use a real `<table>` with `<th scope="col">`, a caption or label, and `aria-sort` on the sorted column.
- Headers that sort are buttons. When a column isn't sorted, its arrow can appear on hover and focus.
- Row actions must show on `:focus-within` and stay in the tab order. If they only appear on hover, keyboard users can't reach them.
- Reserve the space for actions, so nothing moves when they appear.
- A full name in a tooltip isn't enough on touch. Opening the row should show it too.
- Fixed columns and headers need a solid background and a faint edge when content passes under them.
- Let rows grow when people increase text size or spacing. One line is the design, not a fixed height.
- If a row opens something, make the name a link. Don't rely on a click on the whole row.
- Say how many rows there are and which are shown. Selecting all should say if that means this page or everything.
- Keep sorting, filters and the page in the URL.
- Show empty, no results and error states inside the table area.

## Checklist

- [ ] Numbers are right-aligned with equal-width digits
- [ ] The name and header stay visible
- [ ] Missing, zero and loading look different
- [ ] Cut text can be read in full, and no number is cut
- [ ] Actions work by keyboard and touch
