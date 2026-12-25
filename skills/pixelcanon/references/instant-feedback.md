# Instant feedback

- Applies to: likes, checkboxes, reordering, chat messages, orders, any action that waits for a server. Also called optimistic UI.

## Rules

Problem: if the screen changes only after the server replies, every tap feels as slow as the network.

1. **Update first, then send:** change the screen within one frame (about 16ms), then make the request. Don't wait for an 800ms reply.
2. **Safe actions only:** do this when an action rarely fails and can be undone, such as a like, a checkbox or a reorder. Never do it for payments or permanent deletion.
3. **Show what's pending:** give a new item 60% opacity until the server confirms it, then 100%.
4. **Retry quietly:** if the connection drops, queue the change and retry in the background without a spinner.
5. **Undo it visibly:** when retries run out, return to the previous state with a 300ms shake and a message with a Retry button. Never change it back silently.

| Action | Update at once? | While waiting |
|---|---|---|
| Like, check, reorder | Yes | Nothing, or a subtle pending style |
| Chat message | Yes | 60% opacity and a clock icon |
| Payment, booking, permanent delete, access change | No | A busy button that says "Processing…" |

| Part | Mistake | Fix |
|---|---|---|
| Like | Spinner until the server replies | Filled heart and new count at once |
| Offline checklist | Error on every tap | "Offline" label, and changes saved to a queue |
| Failed like | Count drops with no explanation | Shake, then "Couldn't save your like" with Retry |

## How this fits with other topics

- For payments and double presses, see [submit-once.md](submit-once.md). For the busy button, see [disabled-buttons.md](disabled-buttons.md).
- The failure message follows [toasts.md](toasts.md), including how long it stays.
- To undo a normal delete, use the Undo toast there. The delete can show at once if it can still be reversed.

## Implementation notes

- Three questions decide it: does it almost always work, can it be undone, and is a wrong screen for a few seconds harmless? If one answer is no, wait for the server.
- The browser checks a form for speed, and the server checks everything again. Final prices, times and order numbers come from the reply, not from the browser.
- No reply isn't a failure. Ask the server for the status before saying a payment failed.
- Send the wanted result ("liked: true"), not "toggle", so a repeated request does no harm.
- Keep the previous state before you change anything, so you can restore exactly that.
- Taps can overlap. Cancel or ignore older replies, so a slow response doesn't overwrite a newer choice.
- Give each request a unique key, so a retry can't create the item twice.
- Limit the retries and wait longer between them. Retry network errors, not rejections such as "no permission", which need an immediate rollback.
- Keep queued changes if the page closes, or warn people before they leave.
- 60% opacity lowers text contrast. Pair it with an icon or label, and check that the text is still readable.
- Replace the shake with a color or text change under `prefers-reduced-motion`.
- Announce failures to screen readers. Don't announce every success.

## Checklist

- [ ] Safe actions change the screen before the request finishes
- [ ] Payments, access changes and permanent deletes wait for confirmation
- [ ] Pending items look different from confirmed ones
- [ ] Changes made offline are queued and retried
- [ ] Failures restore the old state and explain what happened
