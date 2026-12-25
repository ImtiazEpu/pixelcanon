# Submit once

- Applies to: pay, order, send and create buttons, any request that must not run twice

## Rules

Problem: on a slow connection people tap again, and one purchase becomes two charges.

1. **Block on the first tap:** the first tap sends the request, and later ones do nothing.
2. **Spinner in place:** put it inside the button and keep the width, so nothing below moves.
3. **Guard the code too:** a disabled look isn't enough. Stop the handler while a request is running, and send an idempotency key that the server uses to ignore repeats.
4. **End in a clear state:** a check and the next step, or an error that says what to do. "Card declined. Try another card. Nothing was charged."
5. **Unblock on the response, not a timer:** a button that comes back after 2 seconds can be pressed while the charge is still running.

```js
let pending = false;
let key = crypto.randomUUID(); // one key per purchase, not per tap

async function pay() {
  if (pending) return;
  pending = true;
  render("loading");
  try {
    const res = await fetch("/pay", { method: "POST", headers: { "Idempotency-Key": key }, body });
    if (res.ok) return render("success");
    key = crypto.randomUUID(); // the server answered "no", so the next try is a new one
    render("declined");
  } catch {
    render("unknown"); // no answer: keep the key, so a retry can't charge twice
  } finally {
    pending = false;
  }
}
```

| Result | Show | Key for the next try |
|---|---|---|
| Success | Check, then the receipt | None needed |
| Declined | The reason and what to try | New |
| No answer or timeout | "We're checking your payment" | The same |

## How this fits with other topics

- For the button's look, see [buttons.md](buttons.md). For the payment form, see [checkout.md](checkout.md). For the receipt, see [success-states.md](success-states.md).
- Safe actions such as a like don't need this. See [instant-feedback.md](instant-feedback.md).

## Implementation notes

- The server is the real protection. It stores the key with the result and returns the same result for a repeat. It also covers refreshes, two tabs and automatic retries.
- Follow your payment provider's own rules for keys: how long they last, and which errors allow the same key.
- After a timeout, don't say it failed. Ask the server for the status before you offer another try.
- Say "Nothing was charged" only when the server confirms it.
- Use `aria-disabled` and block the action in code, so the button keeps focus. Announce "Processing payment" and the result.
- Block Enter in the form as well, not only the button.
- Redirect after success, so refreshing doesn't send the form again.
- If it takes more than about 10 seconds, say it's still working, and that it's safe to wait.
- Test with a slow connection, a double tap, a lost connection after sending, and the Back button.

## Checklist

- [ ] A double tap sends one request
- [ ] The server ignores repeats with the same key
- [ ] The layout doesn't move while loading
- [ ] Success, declined and unknown are three different states
- [ ] No timer brings the button back
