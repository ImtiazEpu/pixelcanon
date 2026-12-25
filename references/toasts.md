# Toast notifications

- Applies to: toasts, snackbars, temporary confirmations

## Rules

Problem: short timers, poor placement and missing announcements mean people miss the message.

1. **Duration:** 4 seconds plus 1 second per 10 words. Pause the timer on hover.
2. **Position:** one spot for every toast, bottom right on desktop and bottom center on mobile. Never cover a button.
3. **Stacking:** show 3 at most, stacked on top of each other rather than in a column.
4. **Undo:** a destructive action such as deleting a file gets an Undo for 5 to 8 seconds.
5. **Blocking errors:** show them inline next to the field, not in a toast.
6. **Screen readers:** announce politely with `role="status"`, and leave keyboard focus where it is.
7. **Repeats:** update the existing toast and add a count (such as x3) instead of showing copies.

Edge case: pause the timer while the browser tab is hidden (`visibilityState`), so the toast is still there when the user returns.

## Implementation notes

- Pause on keyboard focus as well as hover, and add a close button.
- Keep the live region in the page from load; one added together with its message may not be announced.
- 5 to 8 seconds is short for keyboard and screen reader users. Offer another way to recover, such as a trash folder.
- On mobile, keep the toast clear of the bottom navigation, safe area and on-screen keyboard.

## Checklist

- [ ] Duration follows 4s + 1s per 10 words, and pauses on hover, focus and hidden tab
- [ ] One position per screen size, never over a button
- [ ] 3 visible at most, and repeats show a count
- [ ] Destructive actions have Undo
- [ ] Blocking errors are inline
- [ ] `role="status"`, focus does not move
