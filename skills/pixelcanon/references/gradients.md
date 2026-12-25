# Gradients

- Applies to: hero backgrounds, cards, buttons, banners, any blend between two or more colors

## Rules

Problem: CSS blends colors in sRGB by default. When the two hues are far apart, the middle turns gray.

1. **Blend in OKLCH:** add `in oklch` to the gradient. The end colors stay the same.
2. **Add a middle stop:** choose the color in the middle yourself when it matters, so it isn't left to the math.
3. **Check the hue gap:** neighboring hues blend well in any color space. Hues on opposite sides of the color wheel need OKLCH or a middle stop.
4. **Add faint grain:** a light noise layer hides the visible steps (banding) in large, dark, slow gradients.
5. **Keep it calm behind text:** use stops that are close in lightness, so every word stays readable.

Midpoint of each blend, calculated:

| Colors | Hue gap | Default sRGB | `in oklch` |
|---|---|---|---|
| `#3B5BDB` to `#F5D90A` | 168° | `#989A72`, gray | about `#00C3AD`, vivid teal |
| `#60A5FA` to `#C084FC` | 51° | `#9094FB`, fine | about `#9296FF`, nearly the same |

| Part | Mistake | Fix |
|---|---|---|
| Blue to yellow | `linear-gradient(90deg, #3B5BDB, #F5D90A)` | `linear-gradient(90deg in oklch, #3B5BDB, #F5D90A)` |
| White text on a gradient | Blue to yellow: 1.4:1 at the yellow end | `#1E40AF` to `#6B21A8`: at least 8.7:1 everywhere |

## How this fits with other topics

- Text must pass at the worst point of the gradient, not on average. See [color-contrast.md](color-contrast.md).
- A gradient in the accent color counts toward the accent share in [color-balance.md](color-balance.md). Use one strong gradient on a screen at most.
- Don't use a gradient to fake depth. See [shadows.md](shadows.md) for elevation.

## Implementation notes

- `in oklch` works from Chrome and Edge 111, Safari 16.2 and Firefox 127. Older browsers ignore the whole declaration, so put a plain gradient first:

  ```css
  background: linear-gradient(90deg, #3B5BDB, #22B8CF, #F5D90A);
  background: linear-gradient(90deg in oklch, #3B5BDB, #F5D90A);
  ```

- OKLCH travels around the color wheel, so new hues appear: blue to yellow passes through green. If those hues are off-brand, choose a middle stop instead.
- `in oklab` adds no extra hues, but it doesn't fix opposite colors. Their middle is still gray.
- Very vivid OKLCH midpoints can fall outside sRGB and shift slightly between screens. Look at the result.
- For grain, use a small tiled noise image or an SVG `feTurbulence` layer at about 3 to 6% opacity, with `pointer-events: none`. Start low, and check that text stays sharp.
- Skip grain on small elements such as buttons, where banding isn't visible.
- Don't use gradient text for anything people need to read, unless every part of it passes contrast.
- Set a solid `background-color` too, as a fallback for the text on top.

## Checklist

- [ ] Hues that are far apart use `in oklch` or a chosen middle stop
- [ ] There is a plain gradient fallback
- [ ] Large dark gradients show no banding
- [ ] Text passes contrast at the worst point
- [ ] The screen has one strong gradient at most
