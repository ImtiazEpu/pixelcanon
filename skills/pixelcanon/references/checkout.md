# Checkout

- Applies to: payment forms, order summaries, card fields, wallet buttons

## Rules

Problem: people leave when they lose sight of the total, meet too many fields or see errors before they finish typing.

1. **The total stays in view:** keep the order summary beside the form on desktop. The amount on the Pay button always matches it.
2. **Recognize the card early:** show the card brand as soon as the first digits identify it. Check whether the number is valid later.
3. **Red waits:** show an error only after people leave the field, never while they type.
4. **The fastest way first:** put wallet buttons such as Apple Pay and Google Pay above the card form, then "Or pay with card".
5. **One column:** labels above fields, one straight path down. Only short pairs, such as expiry and CVC, share a row.

| Part | Mistake | Fix |
|---|---|---|
| Summary | Scrolls away, or appears on the last step | Fixed beside the form, or a summary bar on phones |
| Pay button | "Submit" | "Pay $148.00" |
| Card number | "Invalid" after four digits | The brand icon, and the check on leaving |
| Fields | Two columns that zigzag | One column |

## How this fits with other topics

- For error timing and keyboards, see [text-inputs.md](text-inputs.md). For the whole form, see [form-spacing.md](form-spacing.md).
- For sending money, see [money-screens.md](money-screens.md). For subscriptions, see [billing-pages.md](billing-pages.md).
- For the loading state of the Pay button, see [buttons.md](buttons.md).

## Implementation notes

- Use the payment provider's own card fields. Then card numbers never touch your server.
- One digit isn't always enough to know the brand. A first 4 means Visa, but 3 is shared by several brands, and Mastercard also uses numbers that start with 2. Let the provider detect it.
- Show wallets only on devices that support them, and follow each wallet's button rules.
- Set `autocomplete` for name, email, address and card fields, so browsers can fill them in.
- Show shipping, tax and fees before the last step. Update the summary and the button together.
- Offer guest checkout, and ask about an account after payment.
- Ask only for what you need. Get the postal code before the city if it can fill it in.
- Group card digits in fours on screen, but accept pasted numbers with or without spaces.
- After a declined payment, keep everything except the CVC, say what to try next and confirm that no money was taken, if that's true.
- Block double payments on the server, not only in the button. See [submit-once.md](submit-once.md).
- Trust signs work best near the card field, in plain words. Don't add badges you can't back up.

## Checklist

- [ ] The total is visible the whole time and matches the button
- [ ] Wallets come first where they're supported
- [ ] No error appears while people type
- [ ] The form has one column
- [ ] All costs are shown before the last step
