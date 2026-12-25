# Inline editing

- Applies to: titles, table cells and short fields that people edit where they read them

## Rules

Problem: people don't know a title can be edited, the page jumps when it becomes a field, or a stray click changes a number.

1. **Show that it can be edited:** a light background and a pencil on hover and focus, and a pencil that's always visible on touch.
2. **Nothing moves:** the text and the field have the same font, size, line height and padding. The border is always there, just transparent before editing.
3. **Enter saves, Escape cancels,** and Escape brings the old text back.
4. **One rule for clicking away:** save or discard, the same in the whole product.
5. **Save at once, but keep the text if it fails:** show the old title again, say why, and offer "Retry" with what people typed.
6. **Match the way of editing to the cost of a mistake:** a click is fine for a title. An invoice needs an Edit button.

| Content | How to edit |
|---|---|
| Title, label, task name | Click the text |
| Table of plans or notes | Click or Enter on the cell, with undo |
| Amounts, invoices, legal details | Edit button, then Save and Cancel |
| Several fields that belong together | A form |

| Part | Mistake | Fix |
|---|---|---|
| Hint | None, and people ask how to rename | Pencil and background |
| Switch to a field | 14px becomes 16px and the row grows | Same size and padding |
| Failed save | The typed text is gone | Kept, with Retry |

```css
.title, .title-input {
  font: inherit;
  padding: 8px;
  border: 1px solid transparent;
}
.title-input { border-color: var(--color-control-border); }
```

## How this fits with other topics

- For saving before the reply, see [instant-feedback.md](instant-feedback.md). For documents, see [autosave.md](autosave.md).
- For fields, see [text-inputs.md](text-inputs.md). For tables, see [data-tables.md](data-tables.md).

## Implementation notes

- Saving on clicking away is the better default for titles, because people expect their text to stay. If you discard it, say so and offer it back.
- Put a real button in the text's place, named "Edit title, Q3 Launch Plan", so the keyboard and screen readers can use it. Keep the heading a heading.
- When editing starts, focus the field. When it ends, return focus to the button.
- Don't save on Enter while someone is choosing characters with an input method, as in Japanese or Chinese. Check `event.isComposing`.
- In a field with several lines, Enter makes a new line. Use Ctrl or Cmd with Enter to save, and show buttons.
- Text under 16px in a field makes Safari on iPhone zoom in. Make both the text and the field 16px on touch.
- Check before saving: an empty title goes back to the old one, or shows an error.
- If someone else changed it meanwhile, don't overwrite it in silence.
- People also select and copy text. A plain drag over it shouldn't start editing.
- Show a loading state only if saving takes longer than about a second.

## Checklist

- [ ] It's visible that the text can be edited, also on touch
- [ ] Nothing moves by a single pixel when editing starts
- [ ] Enter, Escape and clicking away behave the same everywhere
- [ ] A failed save never loses the typed text
- [ ] Costly fields need an explicit Edit
