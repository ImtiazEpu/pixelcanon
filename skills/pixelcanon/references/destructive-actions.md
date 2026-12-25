# Destructive actions

- Applies to: deleting, removing people, resetting, cancelling an account, discarding a draft

## Rules

Problem: "Are you sure? Yes / No" gets clicked without reading, and the red button sits where people always press.

1. **Undo first:** if it can be undone, do it and offer Undo. No question needed.
2. **Name the action:** "Delete this project?" with "Keep project" and "Delete project". Never "Yes" and "No".
3. **Say what's lost:** the name, the number and who else is affected: "Q3 Campaign and its 84 files, for everyone on the team".
4. **Keep it out of the usual place:** "Save draft" gets the main spot. "Delete draft" is separate and quieter.
5. **Red is only for destruction:** one red button on the screen means something. Six don't.
6. **A waiting time for the biggest ones:** "Deleted on 27 July. Cancel deletion", with 14 days to change their mind.

| What happens | Protection |
|---|---|
| Can be undone | Undo for a few seconds, and a trash |
| Can't be undone, small | A dialog that names the action |
| Can't be undone, affects others | A dialog with the numbers, and the name typed |
| Whole account or workspace | The same, identity checked, and a waiting time |

| Part | Mistake | Fix |
|---|---|---|
| Buttons | Yes and No | Keep project and Delete project |
| Closing with changes | "Delete draft" in the main spot | "Save draft" there |
| Color | Red tabs, badges, switches and Delete | Only Delete is red |
| Settings | Delete between two switches | Last, in its own section |

## How this fits with other topics

- For the undo message, see [toasts.md](toasts.md). For many items, see [bulk-actions.md](bulk-actions.md).
- For the danger section, see [settings-pages.md](settings-pages.md). For dialogs, see [sheets-dialogs.md](sheets-dialogs.md).
- Error messages also use red. That's fine: they need text and an icon, and shouldn't look like a button.

## Implementation notes

- **Holding a button to delete** is a possible extra for things that can be restored. 300ms is too short, since a slow press takes about as long. Use about 1 second, let people stop by releasing, and show the progress.
- Holding is hard for some people and for the keyboard, and nobody expects it. Always offer another way, such as a normal press that opens a dialog.
- In the dialog, put focus on the safe choice. Enter shouldn't delete by accident, and Escape closes it.
- Don't rely on red alone. The word "Delete" does the work.
- Don't ask for small things. The more questions people see, the less they read them.
- Discarding a draft can often be avoided: save it by itself, and there's nothing to ask.
- During a waiting time, send an email with the date and a link to cancel, and say what still works until then.
- Say truthfully what stays, such as invoices kept for legal reasons.
- Making it hard to delete by accident is good. Making it hard to delete on purpose isn't: keep the option easy to find, without tricks or guilt.
- Check rights on the server, and record who deleted what.

## Checklist

- [ ] What can be undone isn't asked about
- [ ] Buttons name the action, and the text says what's lost
- [ ] The main spot never deletes
- [ ] Red marks only destructive buttons and errors
- [ ] It works without holding, and by keyboard
