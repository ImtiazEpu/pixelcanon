# Dark mode

- Applies to: dark themes, surface colors, text, accents, borders and images on dark backgrounds

## Rules

Problem: a pure black page with pure white text has no depth, and colors and photos from the light theme glare.

1. **Near black, not black:** start the page at a color such as `#09090B`, so there's room for layers.
2. **Lighter means closer:** page, card and menu each get a lighter surface. Shadows barely show on dark backgrounds.
3. **Add a light top edge:** give raised surfaces a 1px top border in white at 10%. It looks like light catching the edge.
4. **Three levels of text, none pure white:** primary, secondary and disabled.
5. **Calm the accent:** use a lighter, less saturated shade of the same hue, with dark text on it.
6. **See-through lines:** use white at 8%, so a line stays visible on every surface. A fixed gray disappears on some.
7. **Dim photos, redraw illustrations:** lower photos to about 90% brightness. Illustrations on white need a dark version.

| Role | Value | Contrast on the card |
|---|---|---|
| Page | `#09090B` | |
| Card | `#18181B` | |
| Menu, dialog | `#27272A` | |
| Primary text | `#E4E4E7` | 14:1 |
| Secondary text | `#A1A1AA` | 6.9:1 |
| Disabled text | `#71717A` | 3.7:1 |
| Accent, such as a blue | `#7FA6E8` instead of `#2563EB` | 7.2:1 instead of 3.4:1 |

| Part | Mistake | Fix |
|---|---|---|
| Page and card | Both `#000000` | `#09090B` and `#18181B` |
| Depth | A large black shadow | The next lighter surface |
| Accent button | A saturated blue that glows | A softer blue with dark text |
| Illustration | A white box | A version drawn for dark |

## How this fits with other topics

- **Solid text colors:** a common recipe is white at 87, 60 and 38%. The values above are solid colors with a similar effect, because transparent text changes contrast with its background. See [color-contrast.md](color-contrast.md).
- The top edge is part of a raised surface, not a divider. [borders.md](borders.md) still applies to lines inside the card.
- Use the same levels as the light theme in [shadows.md](shadows.md), and switch themes through roles, as in [design-tokens.md](design-tokens.md).

## Implementation notes

- Don't invert the light theme. Choose each role again, and test every pair of text and surface.
- Use the disabled color only for controls that are disabled. Hints and placeholders need 4.5:1.
- White text on the softer accent fails at 2.5:1. Near-black text reaches 8.1:1.
- True black can save power on OLED screens. If you offer it, make it a separate option, and separate surfaces with lines.
- Keep a shadow on menus and dialogs over busy content, but don't rely on it.
- Set `color-scheme: dark`, so scrollbars, form controls and the first paint match.
- Follow the system setting by default, let people choose, and apply the choice before the page shows to avoid a flash.
- Dim photos with `filter: brightness(0.9)`. Don't dim photos people came to look at or judge, such as products or their own pictures.
- Check logos, icons, charts and shadows of transparent images. Dark ones can disappear.
- Status colors need lighter shades too. See [status-badges.md](status-badges.md).

## Checklist

- [ ] Page, card and menu have different surfaces, and higher ones are lighter
- [ ] No large area is pure black, and no text is pure white
- [ ] Text and accents pass contrast on every surface they appear on
- [ ] Lines are visible on every surface
- [ ] Images and illustrations don't glare
- [ ] Depth is still clear with every shadow removed
