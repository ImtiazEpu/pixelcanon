# Design tokens

- Applies to: starting a design system, theme files, CSS variables, hardcoded values, adding a second theme, corner radius

## Rules

Problem: values typed straight into components, such as `padding: 13px`, drift apart, and a new theme means editing every file.

Five sets of tokens are enough to turn a plain wireframe into a finished screen.

1. **Color roles:** name colors by their job, such as `--primary`, not by how they look, such as `--teal-500`. Start with background, surface, text, muted and primary.
2. **Spacing on 4:** every gap comes from one scale of multiples of 4.
3. **Type scale:** a few fixed sizes, each with one job.
4. **Nested radius:** outer radius = inner radius + padding. The two curves then run parallel.
5. **Two shadows to start:** a small one for cards that sit on the page, and a large one for things that float, such as toasts.

If the roles are right, switching between light and dark changes only the token values. No component changes.

| Part | Mistake | Fix |
|---|---|---|
| Padding | `padding: 13px` | `padding: var(--space-4)`, 16px |
| Button color | `var(--teal-500)` in the component | `var(--primary)` |
| Card radius 16px, padding 16px, rows 16px | Corners look pinched | Card 24px, rows 8px |

## Starter set

Use this only when a project has no tokens. Replace the primary color with the brand's.

```css
:root {
  color-scheme: light;
  --background: #F4F4F5;
  --surface: #FFFFFF;
  --text: #18181B;
  --muted: #52525B;
  --primary: #0F766E;
  --on-primary: #FFFFFF;

  --space-1: 4px;
  --space-2: 8px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;

  --radius-inner: 8px;
  --radius-outer: calc(var(--radius-inner) + var(--space-4));

  --shadow-sm: 0 1px 2px rgba(24, 24, 27, 0.08), 0 4px 8px rgba(24, 24, 27, 0.08);
  --shadow-lg: 0 1px 2px rgba(24, 24, 27, 0.08), 0 12px 24px rgba(24, 24, 27, 0.08);
}

[data-theme="dark"] {
  color-scheme: dark;
  --background: #09090B;
  --surface: #18181B;
  --text: #FAFAFA;
  --muted: #A1A1AA;
  --primary: #2DD4BF;
  --on-primary: #042F2E;
}
```

Every text pair in this set is at least 4.9:1 in both themes, including `--on-primary` on `--primary`.

## How this fits with other topics

- For values, use [type-scale.md](type-scale.md), [spacing-scale.md](spacing-scale.md) and [shadows.md](shadows.md). Add dialog shadows and a 48px step when you need them.
- In dark mode, add a lighter surface for popovers and a light top edge. See [dark-mode-depth.md](dark-mode-depth.md).
- For how much of each color to use, see [color-balance.md](color-balance.md). Status colors are extra roles, as in [status-badges.md](status-badges.md).
- For the radius scale, rings and edges, see [corner-radius.md](corner-radius.md).

## Implementation notes

- If the project has tokens, extend them. Never add a second set beside them.
- In a larger system, keep two layers: a palette (`--teal-700`) and roles that point to it (`--primary: var(--teal-700)`). Components use only roles.
- Give each fill color a text partner, such as `--on-primary`. White text that works on a dark teal fails on a light one.
- If the padding is larger than the outer radius, the formula gives a negative inner radius. Choose a small inner radius by eye instead.
- Fully round items, such as pills and avatars, don't follow the radius formula.
- Add a token when a value is used for the same purpose in two or more places. Don't make one for every number.
- To clean up a project, search for hex colors and px values in components, group near-duplicates, then replace them one set at a time.
- In Tailwind, put these in the theme configuration, so that classes such as `bg-primary` use them.
- Follow the system theme by default, and let people override it.

## Checklist

- [ ] Components have no hardcoded colors, gaps, font sizes or shadows
- [ ] Color tokens are named by role
- [ ] Every fill has a text color that passes contrast in each theme
- [ ] Nested corners follow outer = inner + padding
- [ ] Switching themes changes token values only
