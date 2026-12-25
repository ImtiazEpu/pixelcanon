# Money screens

- Applies to: banking and wallet apps, balances, transaction lists, transfers, checkout, billing, payment cards

## Rules

Problem: when people can't see at once what they have, what moved and what happens next, an app that handles money feels unsafe.

1. **The balance leads:** make it the largest text on the screen, about 3 times the size of a merchant name.
2. **Every row says which way:** show who, how much, and a `+` or `-` sign.
3. **Review before sending:** show one screen with who, how much, the fee and when it arrives. Put the amount on the button: "Send €120.00".
4. **Show the status:** a transfer moves from Sent to Processing to Completed, with a time for each step. Then show the new balance.
5. **Keep Freeze on the card screen:** one tap to freeze and one to undo, not four levels down in settings.

| Text | Size |
|---|---|
| Balance | about 50px |
| Merchant or person | 17px |
| Date and details | 13px |

| Part | Mistake | Fix |
|---|---|---|
| Refund row | "€19.99, Card" | "Refund, Parcelbox, +€19.99" |
| Send flow | The money leaves right after the amount is entered | Amount, review, then sent |
| After sending | Only "Success" | Status steps, the receipt and the new balance |
| Lost card | Settings, Security, Cards, Freeze | A Freeze button under the card |

## How this fits with other topics

- The balance is an intentional exception to the sizes in [type-scale.md](type-scale.md). Use one such number per screen.
- Don't show a payment as done before the server confirms it. See [instant-feedback.md](instant-feedback.md).
- For the Pending and Completed badges, see [status-badges.md](status-badges.md). For amounts in tables, see [table-density.md](table-density.md).

## Implementation notes

- Don't rely on green and red. The sign carries the meaning, and color only supports it.
- Use `font-variant-numeric: tabular-nums` and align amounts to the right.
- Format amounts with `Intl.NumberFormat`, using the user's locale and the account's currency. Store them as whole minor units or decimals, never as floating point.
- The decimals of a large balance can be smaller and quieter, but they must stay readable.
- Leave room for long balances and other currencies. Shrink the text instead of cutting off digits.
- Screen readers should hear "minus 4 euros 20", so check how the sign is read. A real minus sign (U+2212) looks better than a hyphen, but test it too.
- Say if a transfer can't be undone, and show currency conversion with its rate on the review screen.
- Disable the send button after the first tap, and use an idempotency key on the server, so a retry can't pay twice.
- Design the failed state: say whether money left the account and what to do next.
- Freezing should apply as soon as the server confirms it. Until then, show it as pending. Say what still works, such as existing subscriptions, if that's true for the product.
- Let people hide the balance in public. Show only the last four digits of a card, and ask for authentication before showing more.

## Checklist

- [ ] The balance is the largest text on the screen
- [ ] Every transaction has a name, an amount and a sign
- [ ] A review step shows who, how much, the fee and when
- [ ] Transfers show pending, completed and failed states
- [ ] Freeze is on the card screen, with an equally easy undo
