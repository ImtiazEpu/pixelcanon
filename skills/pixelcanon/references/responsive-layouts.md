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

| Part | Mistake | Fix on a phone |
|---|---|---|
| Table | Eight squeezed columns | Name, amount and status, with the rest in a detail view, or scrolling inside the table's own box |
| Toolbar | Buttons wrap to three lines | The main action visible, the rest in a labeled menu |
| Side menu | Covers the page or disappears | A menu button, or a bottom bar with up to five items |
| Dialog | A small box with its own scrolling | A full-width sheet with the action in view |
| Two-column form | Two narrow columns | One column |

## Research check

These follow [WCAG 2.2](https://www.w3.org/TR/WCAG22/): 1.4.10 Reflow (320px), 2.5.8 Target Size Minimum (24px, level AA) and 2.5.5 Target Size Enhanced (44px, level AAA).

## How this fits with other topics

- For side margins and line length, see [readable-text.md](readable-text.md).
- For table rows on touch devices, see [table-density.md](table-density.md).

## Implementation notes

- Prefer layouts that adapt without breakpoints, such as wrapping flex rows and `minmax()` grids. Use container queries for reused components.
- Use `min-width: 0` on flex and grid children that hold long text.
- Use `dvh` instead of `vh` for full-height screens, and add `env(safe-area-inset-bottom)` under fixed bars.
- Check that a fixed bottom bar doesn't cover the last item or the focused field when the keyboard opens.
- Keep the visual order and the source order the same, so keyboard and screen reader users get the same sequence.
- Never block zooming. Test at 200% zoom, which behaves like a narrow screen.
- Set image sizes in advance, and serve smaller files to phones.

## Checklist

- [ ] No sideways scrolling at 320px
- [ ] Main controls are about 44px on touch screens
- [ ] The main action is visible without scrolling or a menu, where possible
- [ ] Nothing is available only on hover
- [ ] The page works at 200% zoom
