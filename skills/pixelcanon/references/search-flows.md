# Search and filters

- Applies to: search on phones, booking and travel flows, filter panels, map and list results

## Rules

Problem: a search form squeezed between offers and tabs competes with everything around it, and filters often lead to an empty result.

1. **One screen, one task:** on a phone, tapping the search bar opens a full-screen sheet with nothing else on it.
2. **One step at a time:** ask where, then when, then who. A finished step folds to one line that people can tap to change.
3. **The count is on the button:** update "Show 68 places" as filters change, so people see what's left before they apply them.
4. **Map and List share one button:** put it in the same place on both views, low on the screen where a thumb reaches.
5. **Help before typing:** show recent searches and nearby suggestions as soon as the field opens. One tap can fill the whole search.

| Part | Mistake | Fix |
|---|---|---|
| Phone search | A form between a banner and tabs | A full-screen sheet |
| Steps | Every field open at once | One open, the others one line each |
| Filter button | "Apply" | "Show 9 places" |
| Map switch | A small icon at the top | A labeled pill at the bottom |
| Empty field | Blank until people type | Recent searches, then suggestions |

## How this fits with other topics

- For no results, see [screen-states.md](screen-states.md). For the button, see [buttons.md](buttons.md).
- For sheets and touch targets, see [responsive-layouts.md](responsive-layouts.md).
- On desktop there's room to show all steps in one bar. Keep one panel open at a time.

## Implementation notes

- Let people do the steps in any order and skip any that aren't required. "Any week" is a good default.
- When the count reaches 0, say which filter to remove, and don't let people walk into an empty page. For large or slow counts, use "Show 300+ places".
- Wait about 300ms after the last change before asking for a new count, and ignore old replies. Keep the button's width steady.
- Announce the new count to screen readers with `role="status"`.
- The sheet needs a close button, focus moved inside, and focus back on the search bar when it closes. The phone's Back action closes it too.
- Keep search and filters in the URL, so Back, refresh and sharing work.
- Show active filters on the results page, each with a way to remove it, and offer "Clear all".
- Let people delete recent searches. Don't show them on shared devices or before sign-in without a good reason.
- Ask for location only when people choose something nearby, not when the page loads.
- A price slider needs number fields too, since exact values are hard to set by dragging.

## Checklist

- [ ] Phone search opens on its own screen
- [ ] Finished steps fold to one line and can be changed
- [ ] The filter button shows a live count, including 0
- [ ] The map and list switch stays in one place
- [ ] The empty field offers recent or suggested searches
