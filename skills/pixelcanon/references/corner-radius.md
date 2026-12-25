# Corner radius

- Applies to: cards, buttons, inputs, chips, sheets, images, focus and selection rings

## Rules

Problem: one radius for everything makes small parts look like bubbles, large parts look sharp and nested corners look pinched.

1. **Radius follows size:** use a short scale, and give larger parts larger corners.
2. **Nested corners share a center:** inner radius = outer radius - padding. A 12px card with 8px padding holds 4px parts.
3. **Fully round is for one line:** chips, avatars and switches. A card or a button that wraps needs a real number.
4. **No corner where it touches an edge:** a bottom sheet has `16px 16px 0 0`.
5. **Rings grow outward:** ring radius = the part's radius + the gap. An 8px card with a 2px gap gets a 10px ring.
6. **Let the card cut the image:** use `overflow: hidden` on the card when the image reaches its edges. With padding, use rule 2.

| Token | Radius | Use for |
|---|---|---|
| `sm` | 4px | Chips, badges, checkboxes |
| `md` | 8px | Buttons, inputs |
| `lg` | 12px | Cards |
| `xl` | 16px | Dialogs, sheets |
| `full` | 9999px | Avatars, switches, one-line pills |

| Part | Mistake | Fix |
|---|---|---|
| Everything | `border-radius: 8px` | The scale above |
| Tray in a card | 12px inside 12px | 4px, with 8px padding |
| Bottom sheet | Four round corners | Only the top two |
| Selected card | A ring with the card's radius | The radius plus the gap |

## How this fits with other topics

- [design-tokens.md](design-tokens.md) uses the same nested rule from the other side: outer = inner + padding.
- For sheets, see [sheets-dialogs.md](sheets-dialogs.md). For focus rings, see [text-inputs.md](text-inputs.md).

## Implementation notes

- If the project has a radius scale, keep it. The style can be rounder or sharper, as long as the steps are consistent.
- When padding is larger than the outer radius, the formula gives 0 or less. Then choose a small radius from the scale. The two corners are too far apart to compare.
- With uneven padding, use the smaller side.
- `outline` follows the part's corners in current browsers and adds the offset itself. For rings made with `box-shadow` or an extra element, add the gap yourself.
- `overflow: hidden` also cuts focus rings, menus and shadows inside the card. Put it on the image's wrapper, and give that the card's top corners.
- Leave the corner square between joined parts, such as an input and its button.
- A floating toast keeps all four corners. One attached to an edge doesn't.
- A border takes space too: the inner edge of a 12px corner with a 1px border is 11px.

## Checklist

- [ ] Every radius comes from the scale
- [ ] Nested corners follow the padding
- [ ] Nothing with several lines is fully round
- [ ] Parts on an edge have square corners there
- [ ] Rings and images follow the corner
