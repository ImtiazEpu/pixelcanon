# Icons

- Applies to: navigation, buttons, empty states, feature lists, choosing an icon library

## Rules

Problem: icons mixed from several libraries look inconsistent, and default settings make a product look like many others.

1. **One set per product:** don't mix libraries. Differences in stroke, corners and proportions show at once.
2. **One stroke width:** use the same stroke everywhere, instead of each library's default.
3. **Match the text:** choose a stroke that fits the weight of the label beside it. For example, a 1.5px stroke suits font weight 500.
4. **Styles carry meaning:** within one set, use outline for normal items and solid for the active one. Keep decorative styles such as duotone for marketing pages.
5. **Choose by need:** pick the library for its coverage and style, not because it came with the starter kit.

## Choosing a library

| Library | License | Icons | Default stroke | Good for |
|---|---|---|---|---|
| [Lucide](https://lucide.dev) | ISC | About 2,500 | 2px | A safe general choice. Very common, so change the stroke |
| [Phosphor](https://phosphoricons.com) | MIT | About 1,500, in 6 styles | Set by weight | One family for both app and marketing pages |
| [Heroicons](https://heroicons.com) | MIT | About 320 | 1.5px | Small, clean sets, with outline, solid and small sizes |
| [Tabler](https://tabler.io/icons) | MIT | About 5,700 outline | 2px | Unusual subjects, such as a forklift |
| [Iconoir](https://iconoir.com) | MIT | About 1,400 | 1.5px | Light, editorial pages and empty states |

Counts are files in each npm package in December 2026. Check the library for current numbers.

## Implementation notes

- If the project already has an icon set, keep it. Switch only when asked, and then replace every icon.
- Check that the library covers your unusual subjects before you commit to it. If one icon is missing, draw it on the same grid and stroke.
- A stroke scales with the icon. A 1.5px stroke drawn at 24px becomes 1px at 16px, so use the library's small size or an absolute stroke setting.
- Use a few fixed sizes, such as 16, 20 and 24px. Set color with `currentColor`.
- Hide decorative icons from screen readers with `aria-hidden="true"`. Give icon-only buttons an accessible name.
- Don't show the active item with a solid icon alone. Add a background, text weight or `aria-current="page"`.
- Import only the icons you use, and keep the license text the library requires.

## Checklist

- [ ] All icons come from one set
- [ ] Stroke width is the same everywhere, and fits the label weight
- [ ] Solid icons mean active or selected, not decoration
- [ ] Icon-only buttons have an accessible name
