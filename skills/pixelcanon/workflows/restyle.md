# Restyle

Improve how an existing screen looks, without changing what it does.

## Limits

- Don't change logic, data, routes, props, copy or the order of the page, unless the user asks.
- Don't replace the brand's colors or fonts. Change how they're used.
- Don't add a library.

If a problem needs a change like that, list it under "Not changed" at the end.

## Steps

1. **Look first.** Read the screen, its tokens and any `DESIGN.md`. Run it or use a screenshot if you can.
2. **Diagnose in this order**, because later steps depend on earlier ones. Read the matching topic for each:
   1. Structure and grouping: `spacing-scale.md`, `form-spacing.md`, `alignment.md`
   2. Type: `type-scale.md`, `readable-text.md`
   3. Color: `color-contrast.md`, `color-balance.md`, `status-badges.md`
   4. Lines and depth: `borders.md`, `shadows.md`, `dark-mode-depth.md`
   5. Balance and emphasis: `visual-balance.md`, `empty-space.md`, `clear-differences.md`
3. **List the changes** before you make them: what, where, old value and new value. For more than a few files, wait for the user to agree.
4. **Apply them with tokens.** Use an existing token when one is close. Add one only when nothing fits. See `design-tokens.md`.
5. **Check that it still works.** Run the project's tests or type check if it has them. Look at every state, a phone width and dark mode.

## Finish

Give a short before and after table, then "Not changed" with anything that needs a decision:

| Part | Before | After |
|---|---|---|
| Gaps | 13, 15, 19 and 22px | 16 and 24px |
| Font sizes | 7 | 4 |
