# Text inputs

- Applies to: text, email, password, phone and code fields, sign-in and checkout forms

## Rules

Problem: inputs are used all the time, but often have no label, a border nobody can see and errors that appear too early.

1. **Label outside:** keep a visible label above the field. A placeholder disappears as soon as someone types, so use it only for an example.
2. **44px tall, 16px text:** the height is easy to tap, and iOS Safari zooms the page when the text is smaller than 16px.
3. **A real focus ring:** 2px in the accent color with a 2px offset. A slightly different border shade is easy to miss.
4. **Border at 3:1 or more** against the background, before anyone touches the field.
5. **Errors after leaving the field:** check when focus moves away, not while someone is typing. Turn the border red and say how to fix it.
6. **Right type and autocomplete:** these bring up the right keyboard and let the phone fill in the answer.

| Field | `type` | `autocomplete` | Also set |
|---|---|---|---|
| Email | `email` | `email` | |
| Phone | `tel` | `tel` | |
| New password | `password` | `new-password` | |
| Current password | `password` | `current-password` | |
| One-time code | `text` | `one-time-code` | `inputmode="numeric"` |

| Part | Mistake | Fix |
|---|---|---|
| Name of the field | `placeholder="Email"` | A `label` that says "Email", and `name@example.com` as the placeholder |
| Border on `#09090B` | `#3F3F46`, 1.9:1 | `#71717A`, 4.1:1 |
| Error | Red while typing "name@exa" | "Enter a valid email" after leaving the field |

## How this fits with other topics

- **Spacing:** labels sit 8px from their field. See [form-spacing.md](form-spacing.md).
- **Borders:** this is the exception in [borders.md](borders.md). Inputs always keep a visible border.
- **Density:** inputs stay at 44px when tables get denser. See [table-density.md](table-density.md).
- **Accent count:** a focus ring is temporary, so it doesn't count in [color-balance.md](color-balance.md).

## Implementation notes

- Connect the label with `for` and `id`. Link the error with `aria-describedby`, and set `aria-invalid="true"`.
- After an error shows, check again while the person types, so the message goes away as soon as it's fixed.
- Don't show "required" errors when someone only tabs through. Check empty required fields on submit, then move focus to the first problem.
- Don't show errors by color alone. Use an icon and text, and keep what the person typed.
- Use `:focus-visible` for the ring, and never remove an outline without a replacement. The ring needs 3:1 against its background.
- Placeholder text needs 4.5:1 too.
- Let people paste, including into password and code fields, and offer a button to show the password.
- Use 44px as a minimum height, so the field can grow with larger text.

## Checklist

- [ ] Every field has a visible, connected label
- [ ] Fields are at least 44px tall with 16px text
- [ ] The focus ring is clear, with a 2px offset
- [ ] The resting border has at least 3:1 contrast
- [ ] Errors appear after leaving the field, and explain the fix
- [ ] `type` and `autocomplete` match the content
