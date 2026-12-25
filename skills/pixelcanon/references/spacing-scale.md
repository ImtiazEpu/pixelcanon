# Spacing scale

- Applies to: every layout, spacing tokens, cleaning up inconsistent margins and padding

## Rules

Problem: gaps chosen one at a time, such as 13, 15 and 19px, make a layout look careless even when nobody can say why.

1. **One scale:** take every gap from a fixed list: 4, 8, 16, 24, 32 and 48px. Move other values to the nearest step.
2. **Space groups things:** use a small gap inside a group and a clearly larger one between groups, such as 8px and 32px. Remove the divider lines.
3. **Three values per screen:** tight 8px, default 16px and section 32px cover most screens.
4. **Space follows type:** larger text needs more room around it. For example, 32px under a page title and 10px vertical padding in a button.
5. **Grid check:** the edges of blocks should land on multiples of 8px. An edge at 221px is off, and 224px is on.

| Screen | Mistake | Fix |
|---|---|---|
| Metric list | Gaps of 13, 15, 19 and 22px | 16px, with 24px before the last item |
| Booking form | 16px everywhere, plus lines | 8px in a group, 32px between groups, no lines |
| Chat | 7 different gaps | 3 gaps: 8, 16 and 32px |
| Settings page | 8px under a large title | 32px under the title |

## How this fits with other topics

- **Values between the steps:** 10px or 12px is fine for padding inside small controls and table cells, as in [table-density.md](table-density.md). Keep gaps between elements on the scale.
- **Specific gaps:** for labels, headings and captions, see [form-spacing.md](form-spacing.md). For the 2 times rule, see [clear-differences.md](clear-differences.md).
- **Left and right edges:** see [alignment.md](alignment.md).

## Implementation notes

- If the project already has a spacing scale, use it, even if its steps differ.
- Define the steps as tokens, and name the three common ones by purpose: tight, default and section.
- Set gaps on the parent with flex or grid `gap`, instead of margins on each child.
- To clean up a project, list every margin, padding and gap, then replace off-scale values. Check each screen, since a wrapped line or a tight container can break.
- Text height can push later blocks off the grid. Use line heights in multiples of 4px, and don't force positions to fix it.
- On large screens, step up a level for page sections, such as 48px instead of 32px.

## Checklist

- [ ] Every gap is on the scale
- [ ] Gaps between groups are clearly larger than gaps inside them
- [ ] Most screens use about three gap values
- [ ] Large headings have more space than small text
