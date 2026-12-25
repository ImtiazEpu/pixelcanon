# Command palettes and launchers

- Applies to: Cmd+K menus, app launchers, quick search, keyboard-first tools

## Rules

Problem: a palette is opened many times a day, so an empty list or a spinner makes the whole product feel slow.

1. **Show the last results first:** display saved results at once, then replace them as new ones arrive.
2. **A thin line, not a spinner:** show loading as a small moving line under the search field. The list stays usable.
3. **The bottom bar names the action:** say what Enter does for the selected row, such as "Copy to Clipboard", always in the same place.
4. **Actions open in a second list:** one shortcut shows everything possible with the selected item, with a shortcut beside each action.
5. **Keep the background visible:** blur what's behind the palette instead of making it dark, so people keep their context.

| Part | Mistake | Fix |
|---|---|---|
| Opening | Empty list and a spinner | Recent results at once |
| New results | Rows jump under the selection | The selected row stays selected |
| Enter | People guess what it does | "Open Command ↵" in the bottom bar |
| More actions | Hidden behind a right click | A searchable list with shortcuts |

## How this fits with other topics

- For shortcuts on toolbars, see [toolbars.md](toolbars.md). For search on phones, see [search-flows.md](search-flows.md).
- This is for palettes only. A dialog that needs a decision should still dim the page. See [sheets-dialogs.md](sheets-dialogs.md).

## Implementation notes

- Mark saved results that may be out of date, and never run a risky action on one without checking it first.
- When fresh results arrive, keep the selected item selected, and don't move rows if someone is about to press Enter.
- Search local commands on every key. Wait about 150ms before asking a server, and ignore old replies.
- Rank by match first, then by how often and how recently someone used an item. Accept small typing mistakes.
- Follow the ARIA combobox pattern: focus stays in the field, `aria-activedescendant` marks the row, and arrows, Enter and Escape work. Escape closes the action list first, then the palette.
- Show the right keys for the system: ⌘ on macOS, Ctrl on Windows and Linux. Check that your shortcut isn't taken by the browser.
- Text on a blurred background needs a nearly solid surface behind it. Offer a solid one under `prefers-reduced-transparency`.
- Put dangerous actions last, in the danger color, and ask before running one that can't be undone.
- Everything in the palette must also be available in the normal interface.
- With no matches, offer something useful, such as searching everywhere.

## Checklist

- [ ] Something useful shows as soon as it opens
- [ ] Loading never blocks typing or choosing
- [ ] The bar says what Enter will do
- [ ] Actions show their shortcuts
- [ ] It works fully by keyboard and with a screen reader
