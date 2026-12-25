# Scroll position

- Applies to: feeds, lists with detail pages, fixed headers, links to sections, infinite scrolling

## Rules

Problem: people open an item far down a list, go back and land at the top, so they have to find their place again.

1. **Going back returns to the same place:** save the position for each history entry and restore it. A new page starts at the top.
2. **A route change isn't a reset:** browsers restore the position after a full page load. In a single-page app, the router has to do it.
3. **Allow for the fixed header:** scroll to the target minus the header's height, or the header covers the row.
4. **Links to sections need room too:** set `scroll-margin-top` on the headings.
5. **Keep the footer reachable:** endless loading pushes it away. Use a "Load more" button, or move the footer links somewhere else.

```css
:root { --header: 64px; }
:where(h2, h3, [id]) { scroll-margin-top: calc(var(--header) + 16px); }
```

| Part | Mistake | Fix |
|---|---|---|
| Back from an article | Top of the feed | The same article, in the same place |
| Section link | The heading is under the header | Heading 16px below it |
| Feed | Loads forever, footer never reached | "Load more" after a few pages |

## How this fits with other topics

- For chats, where new content arrives while people read, see [chat-threads.md](chat-threads.md).
- For keeping search and filters after Back, see [search-flows.md](search-flows.md). For space reserved for images, see [skeletons.md](skeletons.md).

## Implementation notes

- Look for the router's own feature first. Most have one, such as `ScrollRestoration` in React Router. Write your own only if it doesn't cover the case.
- If you do, set `history.scrollRestoration = "manual"`, save the position under the history entry's key, and restore it after the content is on the page. If you set it and don't restore, you make things worse.
- A position is useful only if the page is as tall as before. Keep the loaded items in a cache, or load them again before you scroll.
- For lists that change, save the item's ID and its distance from the top. Go to the item, not to a number of pixels.
- Lists that scroll inside a panel aren't restored by the browser. Save those too.
- Restore without animation. Smooth scrolling here looks like the page is running away.
- Move focus back to the item people opened, so keyboard and screen reader users keep their place as well.
- `scroll-padding-top` on the scrolling container is another way to allow for the header. It also helps when keyboard focus moves under it.
- If the header changes its height, measure it and update the variable.
- With "Load more", put focus on the first new item and say how many were added. Keep the page number in the URL when people need to share or return to it.
- Keep positions for the session only.

## Checklist

- [ ] Back returns to the same item, also after a slow load
- [ ] New pages start at the top
- [ ] The fixed header never covers a target or the focused element
- [ ] The footer can be reached
- [ ] Focus returns to the opened item
