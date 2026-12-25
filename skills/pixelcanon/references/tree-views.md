# Tree views

- Applies to: file explorers, folder lists, nested navigation, category pickers, layer panels

## Rules

Problem: a few levels down, people lose track of which folder an item belongs to.

1. **16px per level, with guide lines:** draw one thin vertical line for each open folder, and highlight the one that holds the selected item.
2. **Rotate one chevron:** turn the same icon by 90 degrees. Don't swap it for another, because the change makes the eye jump.
3. **The keyboard works everywhere:** Up and Down move, Right opens, Left closes.
4. **Load children when a folder opens:** show placeholders inside that folder only. The rest of the tree stays usable.
5. **Folders open while dragging:** hold an item over a closed folder for about 600ms, and it opens, so people can drop it deeper.

| Part | Mistake | Fix |
|---|---|---|
| Indent | 8px and no lines | 16px and a line for each level |
| Open and close | Two different icons | One chevron, rotated in about 150 to 200ms |
| Large folder | A spinner over the whole panel | Three placeholder rows in the folder |
| Drag and drop | Only visible folders accept drops | Closed folders open after a short hold |

## How this fits with other topics

- For placeholder rows, see [skeletons.md](skeletons.md). For icons, see [icons.md](icons.md).
- Guide lines are decoration, so they can be faint, as in [borders.md](borders.md). The highlighted one should be easy to see.

## Implementation notes

- Follow the [ARIA tree pattern](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/): `role="tree"`, `treeitem` and `group`, with `aria-expanded` on folders only.
- Right on an open folder moves to its first child, and Left on a closed item moves to its parent. Add Home, End, Enter and jumping by typing a name.
- Only one item is in the Tab order. Keep focus separate from selection, and make both visible.
- For website navigation with two or three levels, use nested lists with buttons instead of the tree role.
- Make the whole row clickable, and keep rows at least 24px high, or about 44px on touch.
- Dragging needs an alternative, such as "Move to" in a menu. WCAG 2.5.7 requires one.
- Show where the item will land, let Escape cancel, close folders that opened only for the drag, and offer Undo.
- Shorten long names in the middle when the ending matters, such as a file type. Show the full name on hover and focus.
- Show an error with a retry inside the folder if loading fails, and say when a folder is empty.
- Remember which folders were open. Render only visible rows when there are thousands.
- On phones, deep trees run out of width. Show one level at a time with a path above it.

## Checklist

- [ ] Each level has the same indent and a guide line
- [ ] The path to the selected item is easy to follow
- [ ] Every action works with the keyboard
- [ ] Loading one folder doesn't block the others
- [ ] Moving an item is possible without dragging
