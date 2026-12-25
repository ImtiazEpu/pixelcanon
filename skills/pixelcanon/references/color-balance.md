# Color balance

- Applies to: page and screen palettes, accent colors, theme tokens, screens that look busy or cheap

## Rules

Problem: two colors can work well together until a third appears in the same amount, and then nothing leads.

1. **60, 30, 10:** about 60% neutral background, 30% surfaces such as cards and the sidebar, and 10% accent.
2. **The accent is for one action:** save it for the main thing to do on the screen.
3. **Shrink the third color:** if a second bright color appears, keep it to about 10%, for example a small badge and not a full header.
4. **Three accent elements at most:** count everything on the screen that uses the accent color.
5. **Tint the grays:** mix about 4% of the accent hue into neutrals, so the palette feels warm or cool on purpose.
6. **Blur test:** blur a screenshot. You should see three calm zones, not scattered spots of color.

| Screen | Mistake | Fix |
|---|---|---|
| Finance app | Orange header: a 40, 30, 30 split | Neutral header and a small orange badge: 60, 30, 10 |
| Music player | 7 elements in the accent color | 2: the progress bar and the play button |
| Habit tracker | Plain gray surfaces | The same grays with 4% teal |
| Settings | A different bright color for every icon, plus two bright buttons | Neutral icons and one accent button |

## How this fits with other topics

- **Status colors are separate.** Success, warning and danger carry meaning, as in [status-badges.md](status-badges.md), so they don't count toward the three accents. Keep them small and tinted.
- **Placement:** the accent also adds visual weight. See [visual-balance.md](visual-balance.md).
- **Surfaces:** tint all levels with the same hue, and keep their order from dark to light in [dark-mode-depth.md](dark-mode-depth.md).
- **Borders:** a selected or focused item can use the accent, as in [borders.md](borders.md). Count it when it's always visible.

## Implementation notes

- The percentages are estimates by eye. Don't measure pixels, and don't add accent to reach 10%. Less is fine.
- Repeated items, such as filled dots in a tracker, count as one element when they mean the same thing.
- Charts can use more colors when the data needs them. Use a separate chart palette and keep the rest of the screen neutral.
- Mix tints in OKLCH, and keep each gray's lightness the same. Then check that text contrast hasn't changed.
- Text on the accent needs 4.5:1. If the brand color is too light, use dark text or a darker shade for buttons.
- Links in body text can use the accent. Underline them, so they don't depend on color.
- Marketing pages can use color more freely, but the main action should still stand out.

## Checklist

- [ ] Neutrals cover most of the screen
- [ ] The accent marks the main action
- [ ] No more than three accent elements on a screen
- [ ] Grays share one slight tint
- [ ] A blurred screenshot shows clear zones
