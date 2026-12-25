# Color contrast

- Applies to: all text, icons, input borders, placeholders, text on images, light and dark themes

## Rules

Problem: gray text can look fine on a good monitor and still be unreadable for many people, or on a phone in sunlight.

Contrast is a ratio from 1:1 (invisible) to 21:1 (black on white).

1. **Body text:** at least 4.5:1.
2. **Large text:** at least 3:1. Large means 24px and up, or about 19px and up in bold.
3. **Icons and input borders:** at least 3:1 when people need them to use the interface.
4. **Placeholders are text:** they need 4.5:1 too.
5. **Solid grays for each theme:** don't use transparent black or white for text. Its contrast changes with the background.
6. **Text on images:** put a dark layer behind it, and check the ratio at the brightest spot.

Disabled controls and logos are exempt.

| Text | On white `#FFFFFF` | On light gray `#E4E4E7` | On dark gray `#27272A` |
|---|---|---|---|
| Black at 50% | 4.0:1, fails | 3.8:1, fails | 1.2:1, fails |
| Solid gray for that background | `#71717A`, 4.8:1 | `#52525B`, 6.1:1 | `#A1A1AA`, 5.8:1 |

| Part | Mistake | Fix |
|---|---|---|
| Secondary text on white | `#A1A1AA`, 2.6:1 | `#71717A`, 4.8:1 |
| Icons on white | `#D4D4D8`, 1.5:1 | `#71717A`, 4.8:1 |
| White text on a very bright photo | No layer, or black at 40%: 2.9:1 | Black at 55% or more: 4.8:1 |

## Research check

These are the [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA minimums: 1.4.3 for text and 1.4.11 for icons and controls. WCAG defines large text as 18pt, or 14pt bold, which is 24px and 18.66px.

## How this fits with other topics

- For borders and focus rings on fields, see [text-inputs.md](text-inputs.md). For tinted badges, see [status-badges.md](status-badges.md).
- Decorative dividers don't need 3:1, so the faint lines in [borders.md](borders.md) are fine.
- The 15-point gray rule in [clear-differences.md](clear-differences.md) is about telling two surfaces apart. It doesn't replace a contrast check.

## Implementation notes

- Calculate ratios from the final colors. Don't estimate by eye, and don't round up: 4.49:1 fails.
- Blend transparent colors with their background before you calculate.
- Store text colors as pairs, one for each theme and surface, and test every pair automatically.
- Check hover, selected, visited and error states too, and text on colored buttons.
- Limit the dark layer to the area behind the text with a gradient, so the image stays visible.
- When the image can change, test with a nearly white one, or put the text on a solid surface instead.
- Exempt doesn't mean unimportant. If people need to read a disabled control, keep it readable and say why it's disabled.
- Passing the minimum doesn't make small text comfortable. Aim for 7:1 for long reading.

## Checklist

- [ ] Body text and placeholders reach 4.5:1
- [ ] Large text, needed icons and input borders reach 3:1
- [ ] Text colors are solid, with a value for each theme
- [ ] Text on images passes at the brightest spot
- [ ] Ratios were calculated, not judged by eye
