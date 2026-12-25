# Alignment

- Applies to: page layouts, cards, lists, forms, tables, dashboards

## Rules

Problem: when each block starts at its own horizontal position, the layout looks unfinished.

1. **Few left edges:** 1 main edge per screen, and 2 or 3 in total at most.
2. **Exact or clearly offset:** offsets of 1 to 4px look accidental. Use the same position, or make the indent at least 16px.
3. **8px grid:** put every edge on it, such as 16, 24 and 32px.
4. **Table columns:** numbers align right, text aligns left.
5. **Shared edges:** line up each element with at least one other element.

| Screen | Mistake | Fix |
|---|---|---|
| Profile | 6 left edges | 2 left edges |
| Contact list | Avatars 3px off the title's edge | 0px, or a clear 24px indent |
| Form | Edges at 13, 19 and 27px | Edges at 16, 24 and 32px |
| Data table | Numbers centered | Text left, numbers right |
| Dashboard | Badge and button aligned with nothing | Badge inside its card, button on the cards' right edge |

## Implementation notes

- Set the main edge once, with container padding, instead of repeating margins on each child.
- Icons and text buttons often have built-in padding that shifts their visible edge by a few pixels. Align what people see, not the box.
- Use tabular figures and the same number of decimals in number columns, so digits line up.
- Align each column header the same way as its cells.
- Treat IDs, phone numbers and postcodes as text and align them left.
- Use logical properties (start and end) so alignment flips correctly in right-to-left languages.

## Checklist

- [ ] 1 main left edge, 3 at most in total
- [ ] No edges 1 to 4px apart
- [ ] Edges sit on the 8px grid
- [ ] Table numbers right, text left, headers match
- [ ] Every element shares an edge with another
