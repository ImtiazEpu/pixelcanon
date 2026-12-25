# Dark mode depth

- Applies to: dark themes, cards, popovers, surface tokens
- Status: incomplete, more rules are planned

## Rules

Problem: page, card and popover share one flat color, so dark mode has no depth.

1. **Three levels:** page, card and popover each get their own surface color.
2. **Lighter means closer:** the page is darkest, the card is lighter and the popover is lightest.

## Implementation notes

- Name surface tokens by level, and use the same levels as the shadow tokens (see shadows.md).
- Check text contrast on the lightest surface as well as the darkest.
