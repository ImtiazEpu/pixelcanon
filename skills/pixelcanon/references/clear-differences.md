# Clear differences

- Applies to: type sizes, spacing, grays and surfaces, card sizes, any design tokens with levels

## Rules

Problem: two values that are close but not equal look like an error, not a choice.

1. **Match or contrast:** make two elements identical, or clearly different. A size difference under about 10% looks accidental.
2. **Headings:** at least 1.5 times the body size, such as 24px over 16px.
3. **Grays:** use the same gray, or keep them at least 15 lightness points apart.
4. **Gaps:** make two gaps equal, or make one double the other.
5. **Few levels:** use 3 or 4 levels for each property, with nothing in between.

| Property | Mistake | Fix |
|---|---|---|
| Card size | 6% larger | 80% larger, or equal |
| Heading over 16px body | 18px | 24px |
| Card on a 14% lightness background | 17% | 29% |
| Gaps in a settings list | 12px and 14px | 12px in a group, 24px between groups |
| Text sizes on a product card | 13, 14, 15, 16, 17, 18 and 20px | 14, 18 and 28px |

## How this fits with other topics

- **Surfaces and dividers:** [borders.md](borders.md) uses small background shifts and faint lines on purpose, to group content quietly. Apply the 15-point rule when two grays must be told apart, such as selected and unselected.
- **Shadows:** opacity can change slightly between levels, because the drop and blur already differ clearly. See [shadows.md](shadows.md).

## Implementation notes

- Measure lightness in OKLCH or HSL, and use one of them throughout. The same number doesn't look the same in both.
- Lightness distance isn't a contrast check. Text still needs 4.5:1, and control outlines need 3:1.
- To clean up a project, list every font size, gap and gray in use, then merge near-duplicates into the closest token.
- A heading in a dense UI can use weight or color instead of 1.5 times the size, if the level is still obvious.
- Don't apply the rule to optical corrections, such as nudging an icon 1px so it looks centered.

## Checklist

- [ ] No two sizes, gaps or grays that are close but not equal
- [ ] Headings are at least 1.5 times the body size, or clearly different another way
- [ ] Gaps are equal or doubled
- [ ] Each property has 3 or 4 levels, defined as tokens
