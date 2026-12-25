# White space and grouping

- Applies to: forms, settings pages, order summaries, key-value rows, articles, image captions

## Rules

Problem: with equal gaps, a label seems to belong to both the field above and the field below.

1. **Labels:** 8px from their own field, 24px from the field above.
2. **Section headings:** at least 2 times more space above than below.
3. **Label and value pairs:** on a wide row, keep them within about 600px of each other.
4. **Form button:** 16 to 24px under the last field, not pinned in a far corner.
5. **Captions:** the gap to the photo is half the gap to the next paragraph, or less.

| Element | Gap to what it belongs to | Gap to its neighbor | Mistake shown |
|---|---|---|---|
| Field label | 8px below | 24px above | 16px / 16px |
| Section heading | 12px below | 32px above | 16px / 16px |
| Photo caption | 8px above | 24px below | 24px / 24px |
| Form button | 24px above | Not given | Far corner |
| Label and value | 560px apart | Not given | 1180px apart |

## Implementation notes

- Put these gaps in spacing tokens (8, 12, 16, 24, 32) instead of one-off margins.
- Use a single gap per level: a small one inside each field group and a larger one between groups.
- Keep help and error text inside the field group, close to its field, so it doesn't look like the next label.
- Limit the width of key-value lists instead of letting them fill a wide screen. Row dividers help when they must be wide.
- Spacing is only visual. Link each label to its field in code, and use `figure` and `figcaption` for captions.
- A sticky button bar on long mobile forms is a reasonable exception to the button rule.

## Checklist

- [ ] Labels are closer to their own field than to the one above
- [ ] Section headings have at least 2x more space above than below
- [ ] Label and value pairs are within about 600px
- [ ] Form button is 16 to 24px under the last field
- [ ] Captions are closer to their photo than to the next paragraph
