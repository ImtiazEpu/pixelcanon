# Kanban boards

- Applies to: task boards, pipelines, drag and drop between columns

## Rules

Problem: moving a card feels uncertain when the board doesn't show what is held, where it will land and whether the column has room.

1. **The held card lifts:** scale it to about 1.03, add a larger shadow and tilt it by about 3 degrees.
2. **The placeholder is as tall as the card:** other cards move aside before the drop, so nothing jumps after it. A thin line isn't enough.
3. **Show the limit in the column header:** write "3 / 4", and add color only when the limit is reached.
4. **Collapse columns, don't scroll sideways:** a collapsed column becomes a narrow strip with its name and count.
5. **Rows, not more boards:** split one board into rows by team or project, so people can see everything together.

| Part | Mistake | Fix |
|---|---|---|
| Dragging | A flat copy of the card | A lifted, tilted card |
| Drop position | A thin line | A space the size of the card |
| Full column | The card goes back with no reason | "Limit reached. Finish one first." |
| 7 columns | Sideways scrolling | Backlog and Done collapsed |
| Two teams | Two boards | One board with two rows |

## How this fits with other topics

- For the shadow of the held card, use the menu level in [shadows.md](shadows.md).
- Update the board at once, and undo it visibly if saving fails. See [instant-feedback.md](instant-feedback.md).
- For what goes on a card, see [cards.md](cards.md).

## Implementation notes

- Dragging needs an alternative. Add "Move to" in the card menu, with column and position. WCAG 2.5.7 requires it.
- For the keyboard: Space picks up, arrows move, Space drops and Escape cancels. Announce each position, such as "In progress, 2 of 4".
- On touch, start dragging after a hold of about 200 to 300ms, so scrolling still works.
- Scroll the column or board when a held card nears the edge.
- Decide with the team whether a limit blocks or only warns. Many teams need exceptions, so a warning is the safer default.
- Mark a full column with text as well as color.
- Remember collapsed columns for each person. Open a collapsed one when someone holds a card over it for about 600ms.
- On phones, show one column at a time with tabs, and move cards through the menu.
- If someone else moves a card, update it without disturbing the one being held.
- Load long columns in parts, and show the full count in the header.
- Remove the tilt and movement under `prefers-reduced-motion`.

## Checklist

- [ ] The held card is clearly lifted
- [ ] The placeholder has the card's height
- [ ] Limits show in the header, with a reason when reached
- [ ] The board fits without sideways scrolling, where possible
- [ ] Cards can be moved without dragging
