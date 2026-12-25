# Free UI fonts

- Applies to: picking a sans-serif for a dashboard, web app or product site, number columns, font licenses

## Rules

Problem: changing one font changes the feeling of a whole dashboard, but most people pick the first safe default.

| Font | Feels | Good for | License |
|---|---|---|---|
| Inter | Neutral and familiar | A safe default with many weights. It looks like many other products. | SIL OFL |
| Geist | Tighter and technical | Developer tools. It has a matching mono for IDs. | SIL OFL |
| IBM Plex Sans | More character | Dense tables and small text | SIL OFL |
| Manrope | Rounder and friendlier | Consumer and finance apps with softer numbers | SIL OFL |
| Satoshi | Geometric and premium | Landing pages and large headings | Fontshare free license |

1. **Test with your own screen:** compare two or three fonts on real data, not on a sample sentence.
2. **Check the numbers:** in a column, turn on `font-variant-numeric: tabular-nums`, or the edge moves from row to row.
3. **Adjust what's around it:** a tighter font can take about -0.03em letter spacing in large text. A rounder font suits larger corners, such as 16px instead of 8px.
4. **Read the license:** free to use doesn't always mean free to share. Satoshi can be used commercially, but its files can't be passed on.

| Part | Mistake | Fix |
|---|---|---|
| Amount column | Proportional digits, with a wobbling edge | `tabular-nums`, aligned right |
| IDs | The UI font | The matching mono, such as Geist Mono |
| Satoshi in an open source repo | Font files committed | A download link or the hosted CSS |

## How this fits with other topics

- Start with [font-choice.md](font-choice.md), which covers fit, loading and how many families to use. This file only compares options.
- For number columns, see [alignment.md](alignment.md) and [table-density.md](table-density.md).
- For which text should be monospace, see [overview-cards.md](overview-cards.md).

## Implementation notes

- If the project has a font, keep it, and use only the number and license rules here.
- Inter, Geist and Manrope have proportional digits by default and support `tabular-nums`. IBM Plex Sans digits already have equal widths.
- Weights in the static packages: Inter and Geist from 100 to 900, Manrope from 200 to 800, and IBM Plex Sans from 100 to 700.
- Inter, IBM Plex Sans and Manrope cover Latin, Greek, Cyrillic and Vietnamese. None of these fonts covers Bangla, Hindi or Arabic. Add a matching family for those, such as Noto Sans Bengali, and list it after the main font.
- Use tight letter spacing only from about 24px up. At body size, leave it at 0.
- Fonts with the same size in CSS can look different in size. Check row heights and cut-off labels after a swap.
- With the SIL OFL, you can bundle and share the files with their license, but you can't sell the font by itself. Licenses can change, so read the current one before you ship.

## Checklist

- [ ] Fonts were compared on a real screen
- [ ] Number columns use equal-width digits
- [ ] The font covers every language in the product
- [ ] The license allows the way you use and share the files
- [ ] Labels and rows still fit after the swap
