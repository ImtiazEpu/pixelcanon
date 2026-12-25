# Bulk actions

- Applies to: tables and lists where people select many items to export, archive, move or delete

## Rules

Problem: "Select all" can mean 6 rows or 247, and people find out which only after they press Delete.

1. **The header checkbox has three states:** empty, some (a dash) and all. Pressing the dash selects all.
2. **Name the number:** after a page is selected, say "6 selected" and offer "Select all 247 matching". Never write only "all".
3. **Selection survives paging:** keep the selected IDs, not the visible rows. Shift and a click selects a range.
4. **Repeat the number on the action:** "Delete 247".
5. **Undo beats "Are you sure?":** delete, say "247 members deleted" and give about 10 seconds to undo.

| Selection | Bar shows |
|---|---|
| None | No bar |
| Some rows | "4 selected", actions, "Clear selection" |
| The whole page | "6 selected", "Select all 247 matching" |
| All matching | "247 selected", "Clear selection" |

| Part | Mistake | Fix |
|---|---|---|
| Header box with 2 of 5 rows | Empty or checked | A dash |
| Select all | Selects 6, but says "All selected" | The number, and a way to select the rest |
| Next page | The selection is gone | Kept, with the total in the bar |
| Delete | A dialog people click through | Undo, and the number on the button |

## How this fits with other topics

- For the mixed checkbox, see [selection-controls.md](selection-controls.md). For the table itself, see [data-tables.md](data-tables.md).
- **Undo time:** [toasts.md](toasts.md) gives 5 to 8 seconds for one item. Use about 10 for many, because a mistake costs more. For confirming, see [destructive-actions.md](destructive-actions.md).

## Implementation notes

- **Undo works only if nothing is really gone yet.** Keep deleted items recoverable on the server for longer than the message is shown, such as in a trash for 30 days, and link to it.
- If an action can't be undone, such as sending 247 emails or removing data for good, use a dialog. Name the number and the effect, and for the most serious ones ask people to type something.
- "All matching" means everything that fits the current filter. Send the filter and the number people saw to the server. If the number has changed a lot, ask again.
- When people change a filter, decide what happens to the selection and show it. The simplest safe rule: "all matching" is cleared, and rows picked by hand are kept and counted.
- Never act on selected rows people can't see without saying so: "12 selected, 4 not shown".
- Show progress for long jobs, and let people leave the page. Report partial results: "240 deleted, 7 failed", with a way to see the 7.
- Hide or explain actions that don't apply to some of the selected rows.
- Put the bar where it doesn't cover rows or move the table when it appears.
- Shift and a click needs another way: Shift with arrow keys and Space, and plain checkboxes on touch.
- Give each checkbox a name, such as "Select Sarah Chen". Announce the number as it changes.
- After deleting, move focus to the table or the next row, and show the empty state if nothing is left.

## Checklist

- [ ] The header box shows empty, some and all
- [ ] The exact number is always visible, and on the action
- [ ] Selection is kept across pages
- [ ] Deleting can be undone, or is confirmed with its effect
- [ ] Partial failures are shown
