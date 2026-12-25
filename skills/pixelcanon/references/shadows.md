# Shadows and elevation

- Applies to: cards, menus, dropdowns, popovers, dialogs, elevation tokens

## Rules

Problem: shadows defined separately in each component end up pointing in different directions.

1. **One light source:** every shadow falls the same way. Straight down is the safe default (horizontal offset 0).
2. **One number per height:** choose the drop, then double it for the blur.
3. **Higher means lighter:** lower the opacity a little at each step up.
4. **Use tokens:** define the three levels once and reuse them.

| Level | Drop | Blur | Offsets and blur |
|---|---|---|---|
| Card | 4px | 8px | `0 4px 8px` |
| Menu | 12px | 24px | `0 12px 24px` |
| Dialog | 24px | 48px | `0 24px 48px` |

## Implementation notes

- Starting point for opacity on light surfaces: 16% card, 14% menu, 12% dialog; adjust by eye.
- Name tokens by level and replace one-off shadows with them.
- In dark mode, add a lighter surface or subtle border at higher levels, since shadows are hard to see.
- Look for non-zero horizontal or negative vertical offsets; these usually break the single light source.
- Bottom sheets and sticky footers may need an upward shadow. Treat them as deliberate exceptions.
- Don't use shadow as the only edge of a control; it disappears in forced-colors mode.

## Checklist

- [ ] All shadows fall straight down
- [ ] Blur is twice the drop
- [ ] Opacity decreases from card to menu to dialog
- [ ] Components use shared tokens, with no one-off shadows
