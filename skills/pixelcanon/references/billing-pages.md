# Billing pages

- Applies to: subscription settings, payment methods, invoices, plan changes, cancellation

## Rules

Problem: people open the billing page to see one number, and it's usually buried under plan features.

1. **Next charge on top:** show the amount, the date and the card before the plan details.
2. **Warn before the card fails:** if the card expires before the next charge, say so on the page with an "Update card" button.
3. **Invoices by date:** order the columns date, amount, status, invoice number, then download. People look for a month, not an ID.
4. **Show the cost before confirming:** a plan change shows what's due today, prorated, and the new monthly price with its start date.
5. **Cancel is a plain link:** put it at the bottom of the page. Don't make it a red button, and don't hide it three menus deep.

| Part | Mistake | Fix |
|---|---|---|
| Top of the page | Plan name and a feature list | "$240.00 on Nov 14, Visa 4242" |
| Expiring card | An email after the payment fails | "Your card expires before your Dec 14 charge" |
| Invoice table | Invoice number first | Date first, number near the end |
| Upgrade | "Confirm" with no amount | "Due today: $60.00. Then $360.00 a month from Nov 14." |
| Cancel dialog | "Are you sure?" | "Your plan stays active until Nov 14. You can still download invoices." |

## How this fits with other topics

- The next charge is this page's one large number, like the balance in [money-screens.md](money-screens.md).
- For Paid, Refunded and Failed, see [status-badges.md](status-badges.md). For the table, see [table-density.md](table-density.md).
- For seats and their cost, see [team-members.md](team-members.md).

## Implementation notes

- Get the prorated amount from the payment provider's preview, not from your own calculation. Include tax, or say that it's added later.
- Put the amount on the button when something is due now: "Pay $60.00 and upgrade". For a downgrade, say when it starts and whether there's a credit.
- Handle special cases at the top: trial ending, no next charge, canceled but still active, past due, and paid by invoice.
- For a failed payment, say when you'll try again and when access ends.
- Compare the card's expiry with the charge date. A card works through the last day of its expiry month. Some providers update cards automatically, so check before you warn.
- In the cancel dialog, both choices must be clear and equally easy to press. One offer to stay is fine; several screens of them aren't. Some places have laws about how easy canceling must be, so check the rules where you sell.
- After canceling, confirm the end date on screen and by email, and offer to resume.
- Show billing only to people with permission, and tell others who to ask.
- Write dates with the year when they could be unclear, and show the currency.

## Checklist

- [ ] The next amount, date and card are at the top
- [ ] An expiring card is flagged before the charge
- [ ] Invoices start with the date and can be downloaded
- [ ] A plan change shows today's cost and the new price before confirming
- [ ] Cancel is easy to find and says what happens next
