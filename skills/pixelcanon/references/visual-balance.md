# Visual balance

- Applies to: page and screen composition, dashboards, landing pages, cards, empty states

## Rules

Problem: when the heavy elements collect on one side or at the top, the layout looks unstable.

1. **Judge weight, not count:** an element gets heavier with size, darkness, color saturation and distance from the center.
2. **Accent as counterweight:** one small, saturated accent can balance a gray block 3 to 4 times its size.
3. **Distance counts:** an element twice as far from the center needs only half the weight to balance.
4. **Fold test:** split the screen down the middle. Neither half should hold more than about 60% of the visual mass.
5. **Weight goes low:** put more of the mass in the lower half.

| Screen | Mistake | Fix |
|---|---|---|
| Dashboard | Gray cards stacked on the left | Two large cards on the left, one accent card at the lower right |
| Inbox | A gray list on the left, nothing opposite | An accent "Compose" button at the lower right |
| Map booking | 78% left, 22% right | A full-width map and an accent button: 56% and 44% |
| Notes editor | Toolbar and images on top: 75% of the mass | Text on top, images and toolbar below: 40% and 60% |

## How this fits with other topics

- **Reading order comes first.** Keep the key message at the top and primary content on the left, as in [content-layout.md](content-layout.md). Balance it with an accent or a lighter arrangement, not by moving it.
- **Empty space can stay empty.** An open area is part of the balance. See [empty-space.md](empty-space.md). Don't add decoration only to fill the lighter side.

## Implementation notes

- In dark mode, judge weight by contrast with the background. Light and saturated elements are the heavy ones.
- The numbers are guides for a visual check. To test quickly, blur a screenshot or squint, and see where your eye lands.
- Check balance at each breakpoint. A single mobile column mostly needs the top and bottom check.
- Standard patterns such as a left sidebar or a top navigation bar are fine. Balance the content area next to them.
- Place accents by importance. If the best counterweight isn't an important action, use a neutral element instead.

## Checklist

- [ ] No half holds more than about 60% of the visual mass
- [ ] The accent balances the heaviest neutral area
- [ ] The layout isn't top-heavy, unless the reading order needs it
- [ ] Balance was checked on desktop and mobile
