# Long content

- Applies to: names, emails, file names, links and numbers that come from real people and real data

## Rules

Problem: the design works with "Sarah Chen". Then a 29-character name pushes the button out of the card.

1. **Let text shrink:** in a flex row, give the text column `min-width: 0`. Otherwise it stays as wide as its content and the ellipsis never shows.
2. **Cut the middle when both ends matter:** `quarterly_rep…nal_v3.pdf` keeps the file type, and `bartholomew.v…@northwind.io` keeps the domain.
3. **Digits of equal width:** use `font-variant-numeric: tabular-nums` for numbers that change, so the unit beside them doesn't move.
4. **Let long strings break:** a link has no spaces. Use `overflow-wrap: anywhere`, which breaks a word only when it doesn't fit.
5. **Test three cases:** empty, 1 character, and a very long name with an emoji.

| Content | Do |
|---|---|
| Person or project name | Cut the end, on one line |
| File name, email, ID | Cut the middle |
| Message, comment, description | Wrap, and break long strings |
| Price, total, error message | Never cut. Give it room |

| Part | Mistake | Fix |
|---|---|---|
| Row with a button | The name pushes Manage outside | The name shrinks, and the button keeps its size |
| File list | Every name ends in "…" with no type | The middle is cut |
| Live numbers | The unit jumps on every update | Tabular digits |
| Link in a message | `word-break: break-all` splits normal words too | `overflow-wrap: anywhere` |

```css
.row { display: flex; gap: 12px; }
.row .text { flex: 1; min-width: 0; }
.row .name { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.row .actions { flex-shrink: 0; }
.message { overflow-wrap: anywhere; }
```

## How this fits with other topics

- For number formats, see [number-formatting.md](number-formatting.md). For columns, see [data-tables.md](data-tables.md).
- For screens with nothing in them, see [screen-states.md](screen-states.md).

## Implementation notes

- `min-width: 0` goes on the flex item that wraps the text, and on every flex item between it and the row. If the flex item itself has `overflow: hidden`, it can already shrink. In CSS grid, use `minmax(0, 1fr)` instead of `1fr`.
- CSS can't cut the middle by itself. Put the name in two parts: the start shrinks with an ellipsis, and the last 8 or so characters keep their size. Give assistive technology the full name once.
- When cutting text in code, count what people see as characters, with `Intl.Segmenter`. Otherwise emoji and scripts such as Bangla can break in the middle of a character.
- Cut text must be readable in full somewhere: on the detail page, by opening the row, or by letting it wrap. A tooltip alone doesn't work on touch.
- If two items look the same after cutting, show more of them or add a second detail.
- Copying must give the full value, not the cut one.
- Plan for translations. Short labels can grow a lot, so don't fix button widths.
- Test at 200% zoom and with larger text, where even normal names become long.
- Set `dir="auto"` on names and messages, so right-to-left text reads correctly.
- Limit very long input in the form, but set the limit well above real names.

## Checklist

- [ ] A 40-character name keeps every button inside
- [ ] File names show their type, and emails their domain
- [ ] A long link doesn't make the page scroll sideways
- [ ] Changing numbers don't move what's next to them
- [ ] The full text can be reached by touch and keyboard
