# Success states

- Applies to: confirmation screens, receipts, "saved" messages, the end of a flow

## Rules

Problem: a check mark with "Success!" and "OK" doesn't say what happened, and leaves people with nowhere to go.

1. **Say what happened:** "Invoice sent to Northwind Labs", with the amount, the recipient and the date.
2. **Offer the next step:** one main action, such as "View invoice", one more, such as "Send another", and a way back.
3. **Match the message to the stakes:** a toast with Undo for a small change people can reverse, and a page that stays for payments.
4. **Show what's still open:** after sending, show Sent, Opened and Paid, with an option to be notified.
5. **Celebrate rarely:** keep confetti for real milestones, such as the first paid invoice, and not for every save.

| What happened | Confirmation |
|---|---|
| Setting saved | A toast with Undo, or the switch itself |
| Message or invoice sent | A message in place, with the next step |
| Payment | A page with the full receipt and a download |
| First big result | A page, with a small celebration |

| Part | Mistake | Fix |
|---|---|---|
| Title | "Success!" | "Invoice sent to Northwind Labs" |
| Button | "OK" | "View invoice" |
| Payment | A toast that disappears in 4 seconds | A receipt that stays, and an email |

## How this fits with other topics

- For how long toasts stay, see [toasts.md](toasts.md). For loading, empty and error, see [screen-states.md](screen-states.md).
- For transfer status, see [money-screens.md](money-screens.md).

## Implementation notes

- Show success only after the server confirms it. For payments that are still processing, say so.
- Give the confirmation its own URL, so refreshing doesn't repeat the action and people can come back to it.
- Include a reference number people can copy when they might need support.
- Move focus to the title on a new page. For a message in place, use `role="status"`.
- Say what happens next and when: "They'll get it in a few minutes. Payment is due Oct 12."
- Don't fill this screen with offers. One relevant suggestion is enough, and it comes after the receipt.
- If part of it failed, say which part: "Sent to 4 people. 1 address didn't work."
- Celebrations must not block the next step. Turn them off under `prefers-reduced-motion`.

## Checklist

- [ ] The title names what happened and to whom
- [ ] There is one clear next step and a way back
- [ ] Payments have a receipt that stays
- [ ] Open steps show their status
- [ ] Celebration is saved for milestones
