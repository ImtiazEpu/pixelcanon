# Charts

- Applies to: dashboard charts, reports, KPI trends, bar and line charts

## Rules

Problem: a chart can use correct data and still mislead, or show so much that nobody finds the answer.

1. **Bars start at zero:** people compare their lengths. With an axis from 900, going from 925 to 1,000 looks 4 times as big, but it's 8% more.
2. **One accent:** color the series that matters and make the others gray.
3. **Label the line where it ends:** write the name beside the line, so nobody has to look back and forth to a legend.
4. **Past 5 series, change the form:** use a sortable table with small trend lines, or a grid of small charts.
5. **Explain the spike:** put the reason on the peak, such as "Launch day".

| Part | Mistake | Fix |
|---|---|---|
| Bar chart | Axis from 900 | Axis from 0 |
| Five plans | Five bright colors | One accent, four grays |
| Names | A legend under the chart | Labels at the line ends |
| 12 customers | 12 crossing lines | A table with usage, trend and change |
| Unusual day | People guess in the comments | A short note on the bar |

## How this fits with other topics

- The highlighted series uses the accent from [color-balance.md](color-balance.md). If every series matters equally, use a separate chart palette.
- For the table version, see [table-density.md](table-density.md). For loading and no data, see [screen-states.md](screen-states.md).
- On overview cards, show a chart only if it helps a decision. See [overview-cards.md](overview-cards.md).

## Implementation notes

- Line charts may start above zero, because people read the slope. Label the axis clearly. Log scales also need a label.
- Start with the question. A single number or a sentence can be better than a chart.
- Make the title say the finding when it's stable: "Pro grew the most this year". For live data, use a plain title.
- Don't rely on color alone. Use labels, different line styles or markers, and at least 3:1 contrast for lines that carry meaning.
- Move end labels apart when they overlap, and drop minor ones on phones.
- Show missing data as a gap, not as zero, and mark a period that isn't finished yet.
- Compare equal periods, and check percentages against the raw numbers.
- Tooltips must work by keyboard and touch. Don't hide key values in them.
- Give each chart a text summary, and offer the data as a table.
- Avoid 3D, two different y axes and pie charts with more than a few slices.

## Checklist

- [ ] Bar charts start at zero
- [ ] One series stands out, or every color has a clear reason
- [ ] Series are labeled directly
- [ ] No line chart has more than 5 series
- [ ] Unusual points are explained
- [ ] The data is available as text or a table
