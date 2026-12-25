# Blank pages and editors

- Applies to: new documents, notes, editors, boards, any screen that opens empty so people can create something

## Rules

Problem: a new page either asks for details before people can type, or opens so empty that they don't know what to do.

1. **The cursor starts in the title:** open the page at once, ready to type. No "Create document" dialog first.
2. **Page actions wait:** show "Add icon", "Add cover" and "Add comment" only when the pointer or focus is near the title.
3. **One gray line teaches the feature:** a hint such as "Press '/' for commands" sits where people type, so it replaces a tutorial.
4. **Hints never look filled in:** make placeholder text clearly weaker than real text, and remove it at the first key.
5. **Starting points disappear:** offer a few choices, such as Table, Board, List and Templates. Hide them when people start typing.

| Part | Mistake | Fix |
|---|---|---|
| New page | A dialog that asks for a name | "Untitled" with the cursor in it |
| Learning | A tutorial panel with 5 steps | One hint in the empty line |
| Hint | As bright as real text, so the page looks finished | Clearly quieter, but readable |
| Templates | A gallery people must close first | Four options under the title |

## How this fits with other topics

- **Contrast:** a hint is still text, so it needs 4.5:1 as in [color-contrast.md](color-contrast.md). Create the difference with real text at 12:1 or more, not with a hint nobody can read.
- This is for screens people fill in themselves. For empty lists and search results, see [screen-states.md](screen-states.md).
- For the first visit to a product, see [first-run.md](first-run.md).

## Implementation notes

- Create the page in the background and save as people type. Don't keep pages that were opened and left empty.
- Moving focus on load is fine here, because people just asked for a new page. Don't do it on pages they came to read. On phones, the keyboard may not open by itself.
- Give the title a real label, such as "Page title". A placeholder isn't a label.
- Actions that appear on hover must also appear on keyboard focus, and stay visible on touch screens.
- Reserve space for hidden actions, so the title doesn't move.
- The command menu needs arrow keys, Enter and Escape, and filtering as people type. Offer the same commands in a visible menu too.
- Don't open the command menu in the middle of a word or a URL. Let people type a normal "/".
- Bring the starting points back if people clear the page.

## Checklist

- [ ] People can type right after opening a new page
- [ ] Hints are readable, clearly weaker than text and gone at the first key
- [ ] Hidden actions work with keyboard and touch
- [ ] Starting points disappear when typing starts
- [ ] Empty, unused pages aren't kept
