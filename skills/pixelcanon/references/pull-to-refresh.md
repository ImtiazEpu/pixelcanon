# Pull to refresh

- Applies to: feeds, inboxes and lists on touch screens

## Rules

Problem: people pull, let go, and can't tell if they pulled far enough or if anything is loading.

1. **A clear line:** refresh only when people let go past a set distance. Below it, the list goes back and nothing loads.
2. **Resistance:** the content moves less than the finger, and less and less the further it goes. In one good example, a 220px drag moves it about 106px.
3. **One indicator:** the ring fills while people pull, closes at the line and then becomes the spinner.
4. **Feedback before letting go:** give one light vibration as people cross the line, so they know it will refresh.
5. **Settle softly:** a small overshoot and back, instead of a hard stop.
6. **Never freeze the list:** people can scroll while it loads, and new items appear in place.

| Part | Mistake | Fix |
|---|---|---|
| Short pull | The spinner appears, but nothing loads | The ring isn't full, and the list goes back |
| Movement | Follows the finger exactly | Resists more with distance |
| Indicator | A ring, then a different spinner | The same ring all the way |
| Loading | The list is blocked | It scrolls, and new items are marked |

## How this fits with other topics

- For keeping people's place when items arrive, see [scroll-position.md](scroll-position.md) and [chat-threads.md](chat-threads.md).
- When refreshing, keep the old content and don't show a skeleton. See [skeletons.md](skeletons.md).

## Implementation notes

- Prefer the system's own control in native apps. On the web, mobile browsers already reload the page with this gesture. If you build your own, set `overscroll-behavior-y: contain` on the scrolling area, or both run.
- Start only when the list is at the very top and the movement is clearly down.
- Choose the distance by testing. About 70px of content movement is a reasonable start.
- Pulling is invisible and needs a drag, so also offer a Refresh button or menu item. It's needed for keyboards, screen readers, a mouse and people who can't drag.
- Let people cancel by moving back up before they let go.
- Ignore a second pull while one is loading.
- Say what happened: new items, "You're up to date", or an error with a retry. Announce it with `role="status"`.
- Keep the spinner for at least about 500ms, so a fast reply doesn't look like a failure.
- If people have scrolled down, don't push the list when items arrive. Show "3 new messages" instead.
- Vibration isn't available in every browser, including Safari on iPhone. Never rely on it alone.
- Remove the overshoot under `prefers-reduced-motion`.
- If the data updates by itself, you may not need this at all.

## Checklist

- [ ] It's clear before letting go whether it will refresh
- [ ] The pull has resistance, and one indicator from start to end
- [ ] The list can be used while loading
- [ ] The result is shown, also when nothing is new or it failed
- [ ] There's another way to refresh
