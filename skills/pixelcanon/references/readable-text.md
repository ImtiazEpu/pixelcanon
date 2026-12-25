# Readable text

- Applies to: articles, docs, emails, help pages, changelogs, any paragraph of body text

## Rules

Problem: when lines are too long, readers lose their place moving from the end of one line to the start of the next.

1. **Line length:** 45 to 75 characters. About 65 works well.
2. **Limit the text, not the page:** put the maximum width on paragraphs, such as `p { max-width: 65ch; }`, not on `body`. Navigation, code blocks and tables stay wide.
3. **Longer lines need more line height:** at about 75 characters, use 1.6 instead of 1.4.
4. **Align left:** don't justify body text. It stretches the spaces and leaves uneven gaps running through the paragraph.
5. **Mobile margins:** keep 16px on each side, so text never touches the screen edge.

| Case | Mistake | Fix |
|---|---|---|
| Blog post | 128 characters per line | 65 characters |
| Docs page | `65ch` on `body` squeezes the sidebar and cuts off code | `65ch` on the text only |
| Email with 75 characters per line | Line height 1.4 | Line height 1.6 |
| Changelog | `text-align: justify` | `text-align: left` |
| Phone | No side padding, 43 characters | 16px padding, 40 characters |

On phones, about 40 characters per line is normal. Don't shrink the text to reach 45.

## Research check

[WCAG 1.4.8](https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html) (level AAA) covers the same ground: at most 80 characters per line, no justified text, and line spacing of at least 1.5 within paragraphs.

## Implementation notes

- `1ch` is the width of the "0" character, which is wider than most letters. In many fonts, `65ch` holds more than 65 characters, so count a real line and adjust.
- Use a unitless line height, so it scales with the font size. Use 1.5 or more for body text, and about 1.1 to 1.3 for large headings.
- Use `text-align: start` in multilingual products, so right-to-left text aligns correctly.
- Keep body text at 16px or larger, and make sure it still works at 200% zoom.
- Let long URLs and code wrap or scroll inside their own box, so they don't widen the page.
- Center only short text, such as a heading with one or two lines.

## Checklist

- [ ] Body text is 45 to 75 characters per line on wide screens
- [ ] The width limit is on the text, and wide content keeps its space
- [ ] Line height is at least 1.5, and about 1.6 for long lines
- [ ] Body text isn't justified
- [ ] At least 16px of space on each side on mobile
