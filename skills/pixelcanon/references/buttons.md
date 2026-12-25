# Buttons

- Applies to: buttons, button groups, submit and cancel actions, loading and disabled states, button components

## Rules

Problem: most buttons are designed only for the normal state, so they fail with a thumb, a keyboard, a slow network or a missing field.

1. **44px tap area:** a button can look 32px tall, as long as the area that reacts is 44px.
2. **Say the action:** use a verb and an object, such as "Create workspace". "Submit" tells people nothing.
3. **One primary:** fill one button. Make the others quieter, so Cancel is plain text or an outline.
4. **Keep the width while loading:** put a spinner in place of the label, keep the size, and ignore further clicks.
5. **Focus is always visible:** show a clear ring for keyboard users. Never use `outline: none` without a replacement.
6. **Disabled says why:** put the reason beside the button, such as "Name your workspace first".

| Part | Mistake | Fix |
|---|---|---|
| Label | "Submit" | "Create workspace" |
| Pair | Two filled buttons | Filled "Create workspace", plain "Cancel" |
| Loading | The button shrinks, and a second click sends again | Same width, one request |
| Disabled | Gray with no explanation | The reason, in text below it |

A small button with a larger tap area:

```css
.button { position: relative; min-height: 32px; }
.button::after { content: ""; position: absolute; inset: -6px 0; }
.button:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; }
```

## How this fits with other topics

- Main buttons beside a 44px input should be 44px tall too, not only their tap area. See [text-inputs.md](text-inputs.md).
- For target sizes and the 24px minimum, see [responsive-layouts.md](responsive-layouts.md).
- Safe actions such as a like don't need a loading state. See [instant-feedback.md](instant-feedback.md).
- For the text color on a filled button, use a pair such as `--on-primary` from [design-tokens.md](design-tokens.md).

## Implementation notes

- Use a real `<button>` for actions and a link for navigation. Set `type="button"` unless it submits a form.
- Tap areas must not overlap. Leave 12px between stacked buttons that each extend by 6px.
- Prefer leaving the button enabled and explaining the problem when it's pressed. Disable it only when the reason is simple and visible. See [disabled-buttons.md](disabled-buttons.md).
- A button with the `disabled` attribute can't get keyboard focus. If people need to find it and hear the reason, use `aria-disabled="true"` with `aria-describedby`, and block the action in code.
- While loading, keep the accessible name and announce the state. For long or important actions, show text such as "Processing…".
- Ignoring clicks in the browser isn't enough for payments or new records. The server needs to reject duplicates too. See [submit-once.md](submit-once.md).
- For dangerous actions, name the result: "Delete project". Don't make it the default focus.
- Style hover, pressed, focus, loading and disabled. Don't rely on hover, since touch screens don't have it.
- Let long or translated labels wrap or widen the button. Don't cut them off.

## Checklist

- [ ] Tap areas are 44px on touch screens and don't overlap
- [ ] Every label names the action
- [ ] There is one filled button per screen or dialog
- [ ] Loading keeps the width and sends one request
- [ ] Focus is visible with the keyboard
- [ ] Disabled buttons have a visible reason
