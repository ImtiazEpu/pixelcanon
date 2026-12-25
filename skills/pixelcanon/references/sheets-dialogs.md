# Sheets, dialogs and drawers

- Applies to: bottom sheets, modal dialogs, side drawers, edit panels, confirmations

## Rules

Problem: the same action can open in a dialog, a sheet or a drawer, and the wrong one hides the information people need.

1. **Keep the page, or stop it:** use a sheet or drawer when people need to see the page behind it, such as editing an address in an order. Use a dialog when they must stop and decide, such as deleting an account.
2. **Three heights for a sheet:** about 15% to peek, 50% for half and 92% for full. It always settles on one of them.
3. **Speed closes it:** a quick flick down closes a sheet even over a short distance. A slow drag closes it only past half of its height.
4. **On desktop, a drawer with limits:** at least 320px wide and at most 40% of the window, so the form fits and the list stays visible.
5. **One at a time:** never stack sheets. Replace the content and offer Back.

| Task | Phone | Desktop |
|---|---|---|
| Edit one thing while seeing the page | Sheet | Drawer |
| Confirm something serious | Dialog | Dialog |
| Long or multi-step work | Full page | Full page |

| Part | Mistake | Fix |
|---|---|---|
| Edit address | A dialog that covers the order | A half-height sheet |
| Sheet height | Stops anywhere | Snaps to a set height |
| Drawer | 240px, or 70% of the window | About 440px |
| Second step | A sheet on top of a sheet | New content with Back |

## How this fits with other topics

- For the shadow of dialogs, see [shadows.md](shadows.md). For buttons in them, see [buttons.md](buttons.md).
- For the phone search sheet, see [search-flows.md](search-flows.md). For small screens, see [responsive-layouts.md](responsive-layouts.md).

## Implementation notes

- Use `<dialog>` with `showModal()` when the page behind can't be used. It handles focus, Escape and the background.
- Give it a title that names it, move focus inside, and return focus to the button that opened it.
- A drawer that lets people keep using the page isn't modal. Don't trap focus in it.
- Every sheet needs a visible Close button. Dragging is an extra, and WCAG 2.5.7 requires an alternative.
- The phone's Back action closes the sheet, not the page.
- If there are unsaved changes, ask before closing, or keep a draft.
- Let the content scroll first. Drag the sheet only from its handle, or when its content is at the top.
- Keep the main button above the keyboard and the safe area.
- For something serious, name the result on the button, such as "Delete account", and don't close when people tap outside.
- Stop the page behind from scrolling. Fade instead of sliding under `prefers-reduced-motion`.

## Checklist

- [ ] The container matches whether people need the page
- [ ] Sheets settle at set heights and have a Close button
- [ ] Drawers are between 320px and 40% wide
- [ ] Only one is open at a time
- [ ] Escape, Back and focus work
