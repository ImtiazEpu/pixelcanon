# Dashboards

- Applies to: overview pages, KPI cards, analytics home screens, dashboards that look generated

## Rules

Problem: a gradient header, four equal cards with colored icons and "Welcome back" fill the screen without saying which number matters.

1. **One flat accent:** use it for the main action. Remove gradients from the header, buttons and charts.
2. **The number is the hero:** drop the colored icon tiles beside each figure.
3. **One main figure, three supporting ones:** make the main card larger, with its breakdown inside.
4. **Shadows only on what floats:** menus and dialogs. Cards on the page get a surface color or a line.
5. **Say something useful:** replace "Welcome back, Jordan" with "Revenue, Aug 1 to 31", and give each number a trend line or a change people can read.

| Part | Mistake | Fix |
|---|---|---|
| Header | Purple gradient | Plain surface |
| KPI cards | Four of the same size | One large, three small |
| Change | "+12.5%" on every card | "+$5,360 since July", with a small trend line |
| Title | A greeting | What is shown, and for which period |

## How this fits with other topics

- For charts, see [charts.md](charts.md). For empty space and focus, see [empty-space.md](empty-space.md).
- For project lists, see [overview-cards.md](overview-cards.md). For tables below the figures, see [data-tables.md](data-tables.md).

## Implementation notes

- Ask which decision the page supports, and pick the main figure from that. If nobody knows, say which one you assumed.
- Always name the comparison: compared with what, over which period. Compare equal lengths of time.
- For percentages such as churn, show the change in points: "1.2%, down 0.3 points".
- Up isn't always good. Color changes by meaning, and add an arrow or sign, so it works without color.
- Use realistic sample data. The same "+12.5%" on four cards is a sign that nobody checked it. Label sample data as such.
- Say when the data was last updated, and mark a period that isn't finished.
- Each figure should open the detail behind it.
- Load each card on its own, so one slow source doesn't block the page.
- On phones, show the main figure first and the others as a short list.
- Use equal-width digits, and shorten large numbers the same way everywhere, with the full value available.

## Checklist

- [ ] One figure is clearly the most important
- [ ] No gradient or icon color without a meaning
- [ ] Every change names its comparison
- [ ] The title says what is shown and for when
- [ ] Shadows appear only on floating parts
