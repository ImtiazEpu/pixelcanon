# Resizable panels

- Applies to: sidebars, split views, editors, any divider people can drag

## Rules

Problem: a 1px divider is hard to grab, and one careless drag can hide a whole panel with no way to get it back.

1. **A wider grab area:** show a 1px line, but let people grab 12px around it.
2. **Set limits:** clamp the width, such as 240px to 640px, so neither side becomes unusable.
3. **Open or closed, nothing between:** below the minimum, snap the panel shut. Never leave a thin strip.
4. **Hold the drag:** keep getting pointer events when the pointer leaves the handle or passes over an embedded page.
5. **Hold the cursor too:** show the resize cursor on the whole page while dragging, so it doesn't flicker.
6. **Remember the width:** restore it after a reload.

| Part | Mistake | Fix |
|---|---|---|
| Divider | 1px to hit | 1px line with a 12px grab area |
| Dragging far left | A 44px strip of icons cut in half | Closed, with a button to open it |
| Embedded page | The drag freezes over it | Capture the pointer |
| Reload | Back to the default width | The width people chose |

## How this fits with other topics

- For drawers over a page, see [sheets-dialogs.md](sheets-dialogs.md). For content that changes with its container, see [tables-on-phones.md](tables-on-phones.md).

## Implementation notes

- Use `setPointerCapture()` on the handle. It keeps the drag alive outside the handle and over embedded pages in most cases. If a page inside an `iframe` still takes the events, set `pointer-events: none` on it while dragging.
- Limit both sides: the panel's maximum also depends on the space the main content needs. Clamp again when the window changes size.
- A 12px area is fine for a mouse. Use at least 24px on touch, or don't offer resizing there and use a drawer.
- Follow the ARIA window splitter pattern: `role="separator"` with `tabindex="0"`, `aria-valuenow`, `aria-valuemin`, `aria-valuemax` and a name. Arrow keys resize, and Enter closes and opens the panel.
- Dragging needs an alternative without it. The keyboard doesn't cover touch and mouse users, so add a button or menu for closing, opening and common widths.
- Double-clicking the handle can bring back the default width. It's an extra, so don't make it the only way.
- After closing, keep the last width, and reopen at that width.
- Apply the saved width before the first paint, or the layout jumps on load. Ignore a saved value that no longer fits.
- Turn text selection off while dragging. End the drag on `pointerup` and `pointercancel`, and let Escape restore the old width.
- Highlight the line on hover and focus.

## Checklist

- [ ] The handle is easy to grab and works with the keyboard
- [ ] Both sides keep a usable width at every window size
- [ ] A closed panel has a visible way to open it
- [ ] The drag survives leaving the handle
- [ ] The width is still there after a reload
