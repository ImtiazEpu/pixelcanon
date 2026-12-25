# Responsive layouts

- Applies to: any page used on phones and desktops, navigation, tables, forms, action bars

## Rules

Problem: a desktop layout that only shrinks leaves tiny targets, sideways scrolling and hidden actions.

1. **Work at 320px wide** with no sideways scrolling, except for things that need two dimensions, such as maps and data tables.
2. **Break where the content breaks:** add a breakpoint when a layout stops working, not for a specific phone.
3. **Touch targets:** at least 24 by 24px, and about 44 by 44px for main controls on touch screens.
4. **Stack by importance:** when columns collapse, the main content and action come first.
5. **Same features everywhere:** move or group controls on small screens, but don't remove them.
6. **Never depend on hover:** everything that appears on hover must also work by touch and keyboard.
7. **Large numbers stay on one line:** about 30px at most in a small phone card, so the sign or currency never sits alone.
8. **Fixed bars leave room:** add space under the content equal to the bar's height, plus the safe area.

| Part | Mistake | Fix on a phone |
|---|---|---|
| Table | Status hidden behind a sideways swipe | A card for each row below about 640px, or the key columns with the rest in a detail view |
| Large number | `+` on one line and `€5.3M` on the next | One line at a smaller size |
| Bottom bar | Covers the last row | Space below the list |
| Toolbar | Buttons wrap to three lines | The main action visible, the rest in a labeled menu |
| Side menu | Covers the page or disappears | A menu button, or a bottom bar with up to five items |
| Dialog | A small box with its own scrolling | A full-width sheet with the action in view |
| Two-column form | Two narrow columns | One column |

## Research check

These follow [WCAG 2.2](https://www.w3.org/TR/WCAG22/): 1.4.10 Reflow (320px), 2.5.8 Target Size Minimum (24px, level AA) and 2.5.5 Target Size Enhanced (44px, level AAA).

## How this fits with other topics

- For hover on touch screens, see [hover-and-touch.md](hover-and-touch.md).
- For side margins and line length, see [readable-text.md](readable-text.md).
- For table rows on touch devices, see [table-density.md](table-density.md). For how to rebuild a table, see [tables-on-phones.md](tables-on-phones.md).

## Implementation notes

- Prefer layouts that adapt without breakpoints, such as wrapping flex rows and `minmax()` grids. Use container queries for reused components.
- Use `min-width: 0` on flex and grid children that hold long text.
- Use `dvh` instead of `vh` for full-height screens, and add `env(safe-area-inset-bottom)` under fixed bars.
- Check that a fixed bottom bar doesn't cover the last item or the focused field when the keyboard opens.
- Keep the visual order and the source order the same, so keyboard and screen reader users get the same sequence.
- For numbers in cards, use `white-space: nowrap`, `font-variant-numeric: tabular-nums` and `clamp()`. Check the longest real value at 320px.
- When people must compare many rows, keep a table that scrolls in its own box, with the first column fixed and a visible hint that there's more.
- Dense buttons can stay small for a mouse. Enlarge them for touch with `@media (pointer: coarse) { .button { min-height: 44px; } }`.
- Inputs under 16px make iOS Safari zoom in. For keyboards, see [text-inputs.md](text-inputs.md).
- Never block zooming. Test at 200% zoom, which behaves like a narrow screen.
- Set image sizes in advance, and serve smaller files to phones.

## Checklist

- [ ] No sideways scrolling at 320px
- [ ] Main controls are about 44px on touch screens
- [ ] The main action is visible without scrolling or a menu, where possible
- [ ] Large numbers stay on one line
- [ ] Fixed bars don't cover the last item
- [ ] Nothing is available only on hover
- [ ] The page works at 200% zoom
