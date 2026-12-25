# Table density

- Applies to: data tables, long lists, inboxes, admin panels, density settings

## Rules

Problem: tall rows hide data, and shrinking only the text leaves the same tall rows with more empty space in them.

1. **Change three values together:** row height, cell padding and font size belong to one density setting.
2. **Three presets:** offer Comfortable, Compact and Dense. Don't offer a slider.
3. **Tables only:** density never changes form inputs. Keep them at 44px.
4. **Saved per user and per view:** a dense invoice table shouldn't make the inbox dense.
5. **Default from the pointer:** start with Comfortable on touch and Compact with a mouse.

| Preset | Row height | Padding | Font size | Default for |
|---|---|---|---|---|
| Comfortable | 52px | 16px | 15px | Touch: `@media (pointer: coarse)` |
| Compact | 40px | 12px | 14px | Mouse: `@media (pointer: fine)` |
| Dense | 32px | 8px | 13px | Chosen by the user |

On one example screen, going from Comfortable to Dense shows 30 rows instead of 12.

## How this fits with other topics

The three font sizes are only 1px apart. That doesn't break [clear-differences.md](clear-differences.md), because only one preset is on screen at a time. For column alignment, see [alignment.md](alignment.md). For table lines, see [borders.md](borders.md). For cells, headers and row actions, see [data-tables.md](data-tables.md).

## Implementation notes

- Set the three values as tokens on the table container, so one attribute changes them all.
- Treat row height as a minimum. Text must be able to wrap or grow when people zoom or increase the font size.
- Use the pointer only for the first default. A saved choice always wins, and hybrid devices can report either pointer.
- Buttons and checkboxes inside dense rows still need a target of at least 24 by 24px, and about 44px on touch.
- Make the control a labeled radio group or segmented control that works with the keyboard.
- Keep the user's scroll position and selection when the density changes.

## Checklist

- [ ] Height, padding and font size change together
- [ ] Three named presets, no slider
- [ ] Form inputs keep their size
- [ ] The choice is saved for each user and view
- [ ] Touch devices start with Comfortable
