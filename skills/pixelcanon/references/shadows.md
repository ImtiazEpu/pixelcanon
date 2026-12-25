# Shadows and elevation

- Applies to: cards, menus, dropdowns, popovers, dialogs, elevation tokens

## Rules

Problem: one dark, black shadow makes a card look dirty, and shadows defined separately in each component point in different directions.

1. **One light source:** light comes from above. Every shadow has a horizontal offset of 0 and a positive vertical offset.
2. **Two layers:** stack a tight contact shadow, `0 1px 2px`, and a wide lift shadow, such as `0 8px 24px`.
3. **Tint it, and keep it light:** use a very dark version of the background hue at about 8%, such as `rgba(24, 24, 27, 0.08)`. Avoid pure black at 25%.
4. **One number per height:** choose how far the lift shadow drops, then make the blur 2 to 3 times that.
5. **Higher means lighter:** lower the lift shadow's opacity a little at each step up.
6. **A fixed scale:** define one shadow each for cards, menus and dialogs as tokens. No component gets its own value.
7. **Dark mode is different:** shadows barely show there. Use a lighter surface and a 1px light border instead. See [dark-mode-depth.md](dark-mode-depth.md).

| Level | Contact layer | Lift layer |
|---|---|---|
| Card | `0 1px 2px` | `0 4px 8px` |
| Card that stands alone, such as a pricing plan | `0 1px 2px` | `0 8px 24px` |
| Menu, dropdown | `0 1px 2px` | `0 12px 24px` |
| Dialog | `0 1px 2px` | `0 24px 48px` |

A complete card shadow in light mode:

```css
box-shadow:
  0 1px 2px rgba(24, 24, 27, 0.08),
  0 8px 24px rgba(24, 24, 27, 0.08);
```

| Part | Mistake | Fix |
|---|---|---|
| Card | `0 4px 20px rgba(0, 0, 0, 0.25)` | Two tinted layers at 8% |
| Direction | One shadow left, one right, one up | All straight down |
| One-off value | `0 9px 17px` in one component | The nearest level from the scale |

## Implementation notes

- Start all lift layers at 8%, and go down to about 6% for dialogs. Adjust by eye on your real background.
- Match the tint to the page: a blue-gray page needs a dark blue-gray shadow. On a neutral page, near-black works.
- Use one card style per page. Don't mix the two card shadows in the same group.
- Look for horizontal offsets, negative vertical offsets and pure black. These are the usual problems in existing code.
- Bottom sheets and sticky footers may need an upward shadow. Treat them as deliberate exceptions.
- Don't use shadow as the only edge of a control; it disappears in forced-colors mode.
- Don't animate `box-shadow` on many items at once. Fade in a second layer with `opacity` instead.

## Checklist

- [ ] All shadows fall straight down
- [ ] Each shadow has a contact layer and a lift layer
- [ ] The color is a tinted near-black at about 8%, not black at 25%
- [ ] The lift blur is 2 to 3 times its drop
- [ ] Components use shared tokens, with no one-off shadows
- [ ] Dark mode uses surfaces and borders for depth
