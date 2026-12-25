# Loading skeletons

- Applies to: feeds, cards, lists, dashboards and other content that takes over a second to load

## Rules

Problem: a spinner says "wait" but not for what, and the page often jumps when the content arrives.

1. **Match the real content:** draw the shapes that are coming, such as a circle for the avatar, a short bar for the name, long lines for text and a block for the image.
2. **Shimmer in the reading direction:** move the light from left to right. The other way feels wrong.
3. **Same slot, no jump:** each shape has the exact size and place of what replaces it, so the layout shift is 0px.
4. **Skip it for safe actions:** a like changes at once, with no loading state, and goes back if the server fails.

| Wait | Show |
|---|---|
| Under 1 second | Nothing extra |
| 1 to 10 seconds, content with a known shape | Skeleton |
| 1 to 10 seconds, no known shape, such as saving or an export | Spinner with a label |
| Over 10 seconds | Progress, and a way to cancel |

| Part | Mistake | Fix |
|---|---|---|
| Feed | One spinner in an empty card | Avatar, name, text and image shapes |
| Shapes | The same three gray bars for every screen | Shapes taken from the real component |
| Arrival | Content pushes the page down | Reserved space with the same height |

## Research check

Skeletons don't reliably make a wait feel shorter. [Nielsen Norman Group](https://www.nngroup.com/articles/skeleton-screens/) says they can, but in a [2017 test by Viget](https://www.viget.com/articles/a-bone-to-pick-with-skeleton-screens) with 136 people, the skeleton did worse than a spinner and a blank screen. The dependable benefit is a stable layout. Making the page load faster still helps more.

## How this fits with other topics

- For empty, error and partial states, see [screen-states.md](screen-states.md). The time limits are the same.
- For updating before the server replies, see [instant-feedback.md](instant-feedback.md).
- A spinner inside a button is still right. See [buttons.md](buttons.md).

## Implementation notes

- Build the skeleton from the real component's layout, so both change together.
- Reserve image space with `aspect-ratio`, or with `width` and `height`.
- Text length isn't known in advance. Use typical line counts, and let the content grow below the first screen.
- Wait about 300ms before showing the skeleton, so fast responses don't flash. Reserve the space from the start.
- Animate one slow, subtle sweep of about 1.5 to 2 seconds, in time across all shapes. Animate `transform`, not `background-position`, in long lists.
- Mirror the direction in right-to-left languages.
- Turn the shimmer off under `prefers-reduced-motion`.
- Hide the shapes from screen readers with `aria-hidden="true"`. Set `aria-busy` on the area and announce "Loading" once.
- If loading fails or takes too long, replace the skeleton with an error and a retry. Never let it run forever.
- When refreshing, keep the old content instead of going back to a skeleton.

## Checklist

- [ ] Shapes match the real content
- [ ] Nothing moves when the content arrives
- [ ] The shimmer follows the reading direction and stops for reduced motion
- [ ] Fast responses don't flash a skeleton
- [ ] A failed load ends in an error with a retry
