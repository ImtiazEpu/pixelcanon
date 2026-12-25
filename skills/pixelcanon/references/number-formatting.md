# Number formatting

- Applies to: amounts, metrics, counts, dates and times in tables, cards and feeds

## Rules

Problem: digits with different widths, left-aligned amounts and long raw values make numbers hard to compare.

1. **Equal-width digits:** set `font-variant-numeric: tabular-nums` in columns and on numbers that change.
2. **Numbers right, text left:** with the same number of decimals, so the decimal points line up.
3. **Short by default, exact on request:** show 3.4M in a card, and 3,400,000 on hover, focus or in the details.
4. **Recent times are relative:** "2h ago" for less than a day, and a date such as "Mar 3" after that.
5. **Pin the currency symbol:** in dense amount columns, align the symbols on the left and the numbers on the right.

| Value | Card | Table or detail |
|---|---|---|
| 1,000,000 users | 1M | 1,000,000 |
| 3,400,000 | 3.4M | 3,400,000 |
| 2 hours ago | 2h ago | Mar 5, 2026, 14:32 |
| 9.99 dollars | $9.99 | `$` on the left, `9.99` on the right |

| Part | Mistake | Fix |
|---|---|---|
| Column | A wobbling right edge | `tabular-nums` and right alignment |
| Metric card | "3,400,000" overflows | "3.4M", with the full value available |
| Activity list | "14:32" with no day | "2h ago" |

## How this fits with other topics

- For table columns, see [data-tables.md](data-tables.md). For fonts with equal-width digits, see [ui-fonts.md](ui-fonts.md).
- For signs, balances and currency in transfers, see [money-screens.md](money-screens.md).

## Implementation notes

- Use the browser's formatters instead of your own: `Intl.NumberFormat`, `Intl.DateTimeFormat` and `Intl.RelativeTimeFormat`.

  ```js
  new Intl.NumberFormat("en", { notation: "compact" }).format(3400000); // 3.4M
  new Intl.NumberFormat("en-IN").format(1234567);                       // 12,34,567
  new Intl.NumberFormat("de", { style: "currency", currency: "EUR" }).format(1234.5); // 1.234,50 €
  ```

- Separators, digit groups, digits and the place of the symbol depend on the language. So pin the symbol only when the column has one currency and its symbol comes first.
- Otherwise, put the currency in the column header, or format each amount as usual.
- Don't shorten money people will pay, balances, or numbers they must compare exactly. Don't mix "980" and "1.2K" in one table column.
- Round once, at the end. If shown parts don't add up to the total because of rounding, say so.
- The exact value must be reachable without a mouse. A tooltip on hover isn't enough.
- Put times in a `<time datetime="…">` element, with the full date and time zone available. Update relative times while the page is open.
- For legal, medical and audit records, show the exact time first.
- Write units next to the number: "240ms", "12 GB". For percentages, say if a change is in percent or in points.
- Use a real minus sign and the same style for negative numbers everywhere.

## Checklist

- [ ] Columns and live numbers have equal-width digits
- [ ] Decimals line up
- [ ] Shortened numbers have an exact value people can reach
- [ ] Relative times switch to dates after a day
- [ ] Formats follow the user's language and currency
