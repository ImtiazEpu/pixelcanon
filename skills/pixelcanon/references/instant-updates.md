# Instant updates

- Applies to: likes, toggles, reordering, orders, payments, any press that needs an answer from a server

## Rules

Problem: a like waits for the server and feels slow, or an order says "Confirmed" before the server agreed.

1. **Small and reversible: show it now.** Change the screen at once, send the request, and go back if it fails.
2. **Money and promises: wait.** Show "Order confirmed" only after the server confirms, with the number it returned.
3. **Check in the browser for speed, on the server for truth:** the form shows mistakes at once, but the server checks everything again.
4. **Show the server's values:** the final price, time and status come from the reply, not from what the browser guessed.
5. **All or nothing:** if an order has several steps, a failure in one must not leave half an order on the screen.

| Action | Show at once? |
|---|---|
| Like, star, mark as read | Yes |
| Reorder, rename, move a card | Yes, with undo or a way back |
| Send a message | Yes, marked "Sending" |
| Pay, book, transfer | No |
| Delete for good, invite, change access | No |

| Part | Mistake | Fix |
|---|---|---|
| Like | A spinner in the heart | Filled at once, and undone if it fails |
| Order | "Confirmed" on press | "Processing payment…" until the reply |
| Failure | The change disappears without a word | It goes back, with the reason and a retry |

## How this fits with other topics

- For double presses and lost replies, see [submit-once.md](submit-once.md). For checkout, see [checkout.md](checkout.md).
- For the busy button, see [disabled-buttons.md](disabled-buttons.md). For the final screen, see [success-states.md](success-states.md).

## Implementation notes

- Three questions decide it: does it almost always work, can it be undone, and is a wrong screen for a few seconds harmless? If one answer is no, wait.
- Keep the old value before changing the screen. On failure, bring it back and say what happened near the item.
- Fast repeated presses can get replies out of order. Send only the last state, or ignore older replies.
- Send the wanted result ("liked: true"), not "toggle", so a repeated request does no harm.
- A failure after people left the page still has to be told, such as in a message or on the item when they return.
- No reply isn't a failure. Ask the server for the status before saying a payment failed.
- Card payments aren't part of a database transaction. If saving fails after the charge, the server must refund or finish the order. The screen should say it's being checked, not that it failed.
- Don't announce small instant changes twice. The new state of the button is enough for screen readers, but announce a failure.

## Checklist

- [ ] Small actions react at once and go back on failure
- [ ] Money, access and permanent deletion wait for the server
- [ ] Failures are explained where they happened
- [ ] Final values come from the server
- [ ] Ten fast presses end in the right state
