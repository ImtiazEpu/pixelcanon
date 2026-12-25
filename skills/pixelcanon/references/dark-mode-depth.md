# Dark mode depth

- Applies to: dark themes, cards, popovers, surface tokens
- Status: incomplete, more rules are planned

## Rules

Problem: shadows barely show on dark backgrounds, so a page, card and popover in one color have no depth.

1. **Three levels:** page, card and popover each get their own surface color.
2. **Lighter means closer:** the page is darkest, the card is lighter and the popover is lightest.
3. **Add a light top edge:** give raised surfaces a 1px top border in white at 10%, such as `1px solid rgba(255, 255, 255, 0.1)`. It looks like light catching the edge.

For example, on a `#09090B` page, a card can use `#18181B` with that top border.

## How this fits with other topics

- The top edge is part of how a raised surface looks, not a divider. [borders.md](borders.md) still applies to lines inside the card, at 6 to 8%.
- Use the same levels as the light mode scale in [shadows.md](shadows.md).

## Implementation notes

- Name surface tokens by level, so each one can set a shadow in light mode and a surface plus edge in dark mode.
- Keep a shadow on menus and dialogs if they open over busy content, but don't rely on it.
- Check text contrast on the lightest surface as well as the darkest.

## Checklist

- [ ] Page, card and popover have different surface colors
- [ ] Higher surfaces are lighter
- [ ] Raised surfaces have a faint light edge
- [ ] Depth is still clear with every shadow removed
