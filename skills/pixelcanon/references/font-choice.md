# Font choice

- Applies to: choosing a typeface, loading web fonts, new products, screens that look like a template

## Rules

Problem: when every product uses the same default font stack, yours looks like a starter template before anyone reads a word.

1. **Choose it on purpose:** a default such as `system-ui` is fine when you decide on it, but not because nobody chose.
2. **Take it from the product's world:** match the feeling of the business. A sturdy, warm sans suits a repair workshop, and a bookish serif suits a bank or publisher better.
3. **Load it for real:** put the font in the page. If it's only installed on your computer, visitors get the fallback.
4. **One family, two weights:** create contrast with size and weight, not with a second and third font.

| Text | Size | Weight |
|---|---|---|
| Screen title | 40px | 700 |
| Card title | 24px | 700 |
| Body, names | 18px | 400 |
| Times, details | 14px | 400 |

| Part | Mistake | Fix |
|---|---|---|
| Bike repair app | The framework's default stack | A sturdy grotesque, such as Bricolage Grotesque |
| Font loading | `font-family` set, but no font file loaded | A font file or link, with `font-display: swap` |
| One card | Three fonts for title, text and time | One family at 400 and 700 |

## How this fits with other topics

- The sizes above are an example. For a full scale, use [type-scale.md](type-scale.md). It uses 600 for emphasis; 700 is fine if you use it everywhere instead.
- For line length and line height, see [readable-text.md](readable-text.md).
- Store the family as a token. See [design-tokens.md](design-tokens.md).

## Implementation notes

- If the project or brand has a font, keep it. Don't change it without asking.
- When you suggest a font, offer two or three with a reason for each, and show them with the product's real name and content.
- Before choosing, check the license, the languages you need, both weights, and figures of equal width for tables. Look at `I`, `l`, `1`, `O` and `0` at 14px.
- A font with a strong character can be tiring in small text. If so, use it for titles and a plain one for the rest, with two families at most. A monospace font for code doesn't count.
- Host the files yourself as WOFF2 when you can. It avoids a request to another company, which some privacy rules restrict.
- Load only the weights and character sets you use. Preload the one file the first screen needs. For more than two weights, a variable font can be smaller.
- `swap` shows the fallback first, so text can jump when the font arrives. Match the fallback with `size-adjust` and `ascent-override`, or let the framework do it, as `next/font` does.
- End every stack with a generic family such as `sans-serif`.
- Test in a private window on a device without the font installed. In the network panel, check that the file loads with status 200.
- System fonts are a good choice for dense tools and apps that should feel native. They load at once and support many languages.

## Checklist

- [ ] There is a reason for the font that fits the product
- [ ] The font loads on a device that doesn't have it installed
- [ ] One family and two weights, with any exception on purpose
- [ ] The font covers every language in the product
- [ ] Text doesn't jump when the font arrives
