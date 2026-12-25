# Cards

- Applies to: card grids, list cards, panels, deciding whether something should be a card

## Rules

Problem: when everything is in a box, cards stop meaning anything, and boxes inside boxes waste space.

1. **One card, one thing:** a card stands for one item with a title, a few facts and somewhere to go. Settings groups are sections, not cards.
2. **The background decides the style:** a border on a white page, a shadow on a tinted page and neither inside a panel.
3. **One surface, one action:** pressing the card opens it. Everything else goes in a menu.
4. **Never put a card in a card:** use headings and dividers inside.
5. **One image shape for the whole grid:** crop images to the same ratio, such as 16:9, and never stretch them.
6. **In dark mode, use a border and a lighter surface** instead of a shadow.

| Page background | Card style |
|---|---|
| White | 1px border, no shadow |
| Light gray, such as `#F4F4F5` | White card with a soft shadow |
| Inside a panel or drawer | No box, only spacing or dividers |
| Dark | Lighter surface and a faint border |

| Part | Mistake | Fix |
|---|---|---|
| Settings | Three cards: Profile, Notifications, Billing | Three headings with rows |
| Card buttons | Archive and Open on every card | The card opens, and Archive is in the menu |
| Grid | Images with different heights break the rows | One ratio, cropped |

## How this fits with other topics

- For shadow values, see [shadows.md](shadows.md). For dark surfaces, see [dark-mode-depth.md](dark-mode-depth.md). For dividers, see [borders.md](borders.md).
- For status and other content on project cards, see [overview-cards.md](overview-cards.md).
- For inner and outer corners, see [design-tokens.md](design-tokens.md).

## Implementation notes

- Use one style for all cards in a group. Different styles are fine only on different backgrounds.
- If people compare many items by the same facts, use a table or list instead.
- Put the link on the title and stretch it over the card with a pseudo-element. Keep the menu button above it. Don't wrap the whole card in a link with other controls inside.
- Show hover and focus on the whole card, and never make a card look clickable when it isn't.
- Use `aspect-ratio` with `object-fit: cover`. Set `object-position` when faces or products get cut off.
- Let a grid handle equal heights. Limit titles to two lines, and keep the full title available.
- Mark up a set of cards as a list, and give each card a heading.
- Plan for missing images and very long names.
- A border on white is decoration, so it can be faint. If it's the only sign that something can be pressed, it needs 3:1.

## Checklist

- [ ] Each card is one item with a title and a destination
- [ ] The style fits the background, and the group matches
- [ ] No card contains another card
- [ ] Images share one ratio and aren't stretched
- [ ] Depth is clear in dark mode without shadows
