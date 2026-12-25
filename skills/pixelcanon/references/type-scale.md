# Type scale

- Applies to: font sizes, headings, line height, font weights, typography tokens

## Rules

Problem: many sizes picked one by one, such as 13, 14, 15, 17, 19, 22 and 23px, compete instead of showing what matters.

1. **One ratio:** start at 16px and multiply by 1.25 for each step. Rounded, that gives 16, 20, 25, 31 and 39px.
2. **Five sizes at most** on one screen. Merge sizes that are 1 or 2px apart.
3. **Body starts at 16px.** Only short labels go smaller, down to 12px.
4. **Tighter as it grows:** use a line height of 1.5 for body text and 1.2 for large titles.
5. **Two weights:** 400 for text and 600 for emphasis. Don't use five.
6. **Rank with color inside a line:** keep one size in a row or card, and use three text colors: primary for what people look for, secondary for support and muted for the rest. Use size to rank whole blocks.
7. **Letter spacing only at the extremes:** tighten large titles by about -0.02em and open small capitals by about 0.05em. Leave body text at 0.

| Step | Size | Line height | Weight | Typical use |
|---|---|---|---|---|
| Label | 12px | 1.5 | 400 or 600 | Badges, old prices, metadata |
| Body | 16px | 1.5 | 400 | Paragraphs, inputs |
| Lead | 20px | 1.5 | 400 or 600 | Intro text, card titles |
| Heading | 25px | 1.2 to 1.3 | 600 | Section headings |
| Subtitle | 31px | 1.2 | 400 or 600 | Page subtitles, large numbers |
| Title | 39px | 1.2 | 600 | Page titles |

The five sizes from 16 to 39px, the label size, and the 1.5 and 1.2 line heights are the core values. The uses and the values between them are suggestions.

## How this fits with other topics

- **Heading contrast:** 20px over 16px is only 1.25 times. For a clear heading, skip a step and use 25px, which meets the 1.5 times rule in [clear-differences.md](clear-differences.md).
- **How many sizes:** aim for 3 or 4 on a screen, and treat 5 as the limit.
- **Dense tables:** 13 to 15px is fine in table rows, as in [table-density.md](table-density.md).
- **Long lines:** raise body line height to 1.6 at about 75 characters. See [readable-text.md](readable-text.md).
- **Icons:** if your labels use 500 instead of 400 or 600, count it as one of your two weights. See [icons.md](icons.md).

## Implementation notes

- Muted text still needs 4.5:1. On white, use `#18181B`, `#52525B` and `#71717A`. A lighter gray such as `#A1A1AA` fails at 2.6:1.
- Large titles of two lines can go down to a line height of 1.1. Check that letters with tails, accents and scripts such as Bangla don't touch.
- Use `font-variant-numeric: tabular-nums` for number columns and for numbers that update live.
- If the project already has a type scale, keep it, even with a different ratio.
- Define sizes in `rem`, so text grows with the user's browser setting: 1, 1.25, 1.563, 1.953 and 2.441rem.
- On phones, use a smaller ratio such as 1.2 for the large steps, or `clamp()`, so titles don't break after every word.
- Keep inputs at 16px or more. iOS Safari zooms in on smaller ones.
- 12px labels still need 4.5:1 contrast. Don't use that size for anything people must read to finish a task.
- Load only the weights you use. If 600 isn't available in the font, use 700 instead of a browser-made bold.
- Choose heading levels by document structure, not by size.

## Checklist

- [ ] Rows use color, not extra sizes, to rank text
- [ ] Every size comes from one scale
- [ ] No more than 5 sizes on a screen
- [ ] Body text and inputs are at least 16px
- [ ] Large titles use a line height of about 1.2
- [ ] Two font weights
