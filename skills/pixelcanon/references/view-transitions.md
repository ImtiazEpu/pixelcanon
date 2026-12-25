# View transitions

- Applies to: a card that opens into a page, reordering lists, theme switches, dialogs that grow from a button

## Rules

Problem: when a screen changes all at once, people lose track of what moved where, and animation libraries add weight.

1. **Same name on both sides:** give the card image and the page header the same `view-transition-name`. The browser animates one into the other.
2. **Every row has its own name:** names must be unique on the page. One duplicate cancels the whole animation.
3. **A theme switch can spread from its button:** animate the new view with a growing circle.
4. **A dialog grows from its button:** move the name from the button to the dialog during the change.
5. **It works between real pages too:** opt in with CSS on both pages. No single-page app is needed.

```css
.card img, .page-header img { view-transition-name: hero; }

/* on both pages, for normal links */
@view-transition { navigation: auto; }

@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*), ::view-transition-old(*), ::view-transition-new(*) { animation: none; }
}
```

```js
function update(change) {
  if (!document.startViewTransition) return change();
  document.startViewTransition(change);
}
```

| Part | Mistake | Fix |
|---|---|---|
| List of cards | Every image is named `hero` | Name only the one that was opened, or use one name per item |
| Rows | The same name twice | `trip-1`, `trip-2`, `trip-3` |
| Old browsers | An error, or nothing happens | The change happens without animation |

## Browser support

- Within one page: Chrome and Edge 111, Safari 18 and Firefox 144.
- Between pages: Chrome and Edge 126 and Safari 18.2. Firefox support isn't complete.

Treat both as an extra. Everything must work without them.

## How this fits with other topics

- For loading states before the new screen is ready, see [skeletons.md](skeletons.md). For dialogs, see [sheets-dialogs.md](sheets-dialogs.md).

## Implementation notes

- Keep it to about 200 to 400ms. Theme spreads can take up to 600ms, since people rarely use them.
- The page can't be clicked during the animation, so don't use it for actions people repeat quickly.
- Fetch the data first and then start the transition. The screen freezes while your change function runs.
- Set names just before the transition and remove them after it, when only one item in a list needs one.
- Images with different shapes stretch while they move. Use the same `aspect-ratio`, or set `object-fit: cover` on both snapshots.
- Move focus and announce the new page title as you would without animation.
- Animate only what helps people follow the change. One or two moving parts are enough.

## Checklist

- [ ] Every name is unique at any moment
- [ ] The change works in browsers without support
- [ ] Reduced motion turns the animation off
- [ ] Data is ready before the transition starts
- [ ] Repeated actions aren't slowed down
