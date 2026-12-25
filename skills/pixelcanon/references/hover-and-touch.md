# Hover and touch

- Applies to: actions that appear on hover, product cards, icon rows, anything used with both a mouse and a finger

## Rules

Problem: actions that appear on hover work on a laptop, but on a phone they're missing, or the first tap opens them instead of doing what people wanted.

1. **Ask what the pointer can do, not which device it is:** put hover styles inside `@media (hover: hover)`.
2. **Hover shows extras only:** the main action is always visible.
3. **Give extras a home on touch:** in the card, in a menu or sheet, or behind a swipe that also has a button.
4. **Enlarge the target, not the icon:** a 20px icon with 12px padding is a 44px target.

```css
@media (hover: hover) {
  .card .extras { opacity: 0; }
  .card:hover .extras,
  .card:focus-within .extras { opacity: 1; }
}

@media (any-pointer: coarse) {
  .icon-button { padding: 12px; } /* 20px icon = 44px target */
}
```

| Part | Mistake | Fix |
|---|---|---|
| Card actions | `opacity: 0` for everyone | Hidden only where hover works |
| First tap | Shows the hover state | Opens the item |
| Detection | `if (isMobile)` | `hover` and `pointer` queries |
| Icon row | 20px targets | 44px targets, same icons |

## How this fits with other topics

- For row actions in tables, see [data-tables.md](data-tables.md). For card menus, see [overview-cards.md](overview-cards.md).
- For target sizes, see [responsive-layouts.md](responsive-layouts.md). For sheets, see [sheets-dialogs.md](sheets-dialogs.md).

## Implementation notes

- After a tap, many mobile browsers keep `:hover` on until people tap somewhere else. If hover also reveals something, the first tap can be used up by it. The media query prevents both.
- `hover` and `pointer` describe the main input. A laptop with a touch screen reports a mouse, so use `any-pointer: coarse` for larger targets, and never make hover the only way.
- Anything shown on hover must also show on keyboard focus.
- Things hidden with `opacity: 0` can still be pressed. That's fine with focus styles, but use `visibility: hidden` if they shouldn't be reachable.
- Use `:active` for press feedback on touch.
- A swipe is hard to discover and needs an alternative, such as a menu button.
- Long press is an extra too. It can clash with text selection and the system's own menu.
- Tooltips don't work on touch. Put important text on the page.
- For content that opens on hover, people must be able to move onto it and close it with Escape, as WCAG 1.4.13 requires.
- Leave space between 44px targets so they don't overlap.
- Test on a real phone, not only with a small browser window.

## Checklist

- [ ] The main action is visible without hover
- [ ] The first tap does what people expect
- [ ] Extras can be reached by touch and keyboard
- [ ] Targets are about 44px on touch, with the icons unchanged
- [ ] No device names are used to decide
