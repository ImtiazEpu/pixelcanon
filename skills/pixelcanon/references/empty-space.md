# Empty space and focus

- Applies to: dashboards, boards, product pages, articles, settings pages
- See also: form-spacing.md for spacing within forms and articles

## Rules

Problem: a screen with no empty area gives nothing priority, so people do not know what to look at first.

1. **Empty share:** leave 30 to 50% of a screen empty.
2. **Grouping:** the space around a group is at least 2 times the space inside it.
3. **Most important element:** give it at least 2 times more room than any other gap.
4. **Line length:** 45 to 75 characters. Narrow the column instead of filling the width.
5. **Out of room:** remove 1 element before shrinking the gaps.

| Screen | Mistake | Fix |
|---|---|---|
| Weather dashboard | 8% empty | 42% empty |
| Task board | 16px everywhere | 8px inside groups, 24px around |
| Product page | 12px around the main button | 32px around the button, 12px elsewhere |
| Article | 112 characters per line | 66 characters per line |
| Settings list | 4px gaps | Promo banner removed, 16px gaps |

## Implementation notes

- Treat 30 to 50% as a check by eye. Dense tools such as data tables can reasonably go lower.
- Set line length on the text container with a `ch`-based maximum width, then check it with real text.

## Checklist

- [ ] The main element is obvious at a glance and has the most room
- [ ] Space around groups is at least 2x the space inside
- [ ] Body text is 45 to 75 characters per line
