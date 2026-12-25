# Pricing pages

- Applies to: plan comparisons, tier cards, monthly and annual switches

## Rules

Problem: three identical cards with twelve check marks each leave people to find the difference themselves.

1. **Highlight one plan:** raise one card and keep the others quieter. If all stand out, none does.
2. **One badge:** put "Most popular" on a single plan. Don't add second-place labels such as "Best value".
3. **List what changes:** start with "Everything in Starter, plus" and name only the 3 or 4 differences.
4. **One filled button:** fill the highlighted plan's button and outline the rest. Name each one: "Start with Team", "Talk to sales".
5. **Write the saving in money:** "Save $98 a year" says more than "-17%".

| Part | Mistake | Fix |
|---|---|---|
| Cards | Three with the same weight | One raised, two quiet |
| Features | 12 check marks in every column | 3 or 4 lines that differ |
| Buttons | Three gradient "Get started" buttons | One filled, two outlined |
| Annual switch | "-17%" | "Save $98 a year": $49 x 12 is $588, and annual is $490 |

## How this fits with other topics

- For the switch, use a segmented control from [selection-controls.md](selection-controls.md). For the raised card, see [shadows.md](shadows.md).
- For the page around it, see [landing-pages.md](landing-pages.md). After people choose, see [checkout.md](checkout.md).

## Implementation notes

- "Most popular" must be true. If you're only recommending a plan, write "Recommended" and say who it's for.
- With annual billing, show the monthly equivalent and the amount charged today: "$41 a month, billed $490 a year". State rounding honestly.
- The saving can differ for each plan. Show it on each card, or name the plan it belongs to.
- Say if tax is extra, what counts as a user, what happens at the limits, and how to cancel.
- Put a full comparison table below the cards for people who need details. Keep its header visible.
- Use the visitor's currency when you can, and let them change it.
- On phones, put the highlighted plan first, or keep the order from cheapest up. Don't hide plans in a carousel.
- Keep prices in place when the switch changes, and use equal-width digits.
- Quiet plans must still be easy to read, at 4.5:1. Don't make the cheap plan look disabled.
- Name plans by who they're for when the names alone say nothing.

## Checklist

- [ ] One plan is highlighted, with a badge that's true
- [ ] Each card lists only what's different
- [ ] One button is filled, and every label is specific
- [ ] Savings are in money, with the amount charged
- [ ] Limits, tax and cancellation are clear
