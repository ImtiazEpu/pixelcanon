# Selection controls

- Applies to: switches, checkboxes, radio buttons, dropdowns, segmented controls, settings pages

## Rules

Problem: a switch, a checkbox and a radio button can all show on or off, but each one promises something different.

1. **A switch acts now, a checkbox waits:** use switches for settings that apply at once, and checkboxes in forms with a Save button. Don't mix them in one form.
2. **Radio buttons for up to 5 options:** with more, use a dropdown.
3. **A segmented control for 2 to 4 short options** that change the view, such as Daily, Weekly and Monthly. All of them stay visible.
4. **A parent checkbox has three states:** checked, empty and mixed.
5. **The whole row is the target:** people can press the text as well as the box, at least 44px high.

| Need | Control |
|---|---|
| On or off, applies at once | Switch |
| On or off, saved with a form | Checkbox |
| Several from a list | Checkboxes |
| One of 2 to 5, worth comparing | Radio buttons |
| One of more than 5 | Dropdown |
| One of 2 to 4 views | Segmented control |

| Part | Mistake | Fix |
|---|---|---|
| Settings form | Switches above "Save changes" | Checkboxes, or switches with no Save button |
| Long list | 9 radio buttons | A dropdown |
| View filter | A dropdown with 3 options | A segmented control |
| Some children checked | An empty parent box | A parent with a dash |

## How this fits with other topics

- A switch updates at once and goes back if saving fails. See [instant-feedback.md](instant-feedback.md).
- For target sizes, see [responsive-layouts.md](responsive-layouts.md). For fields, see [text-inputs.md](text-inputs.md).

## Implementation notes

- Use native inputs inside a `<label>`. For a switch, add `role="switch"` to a checkbox.
- The mixed state is set only in JavaScript, with `element.indeterminate = true`. Pressing a mixed parent usually checks everything.
- Group radio buttons and checkboxes in a `<fieldset>` with a `<legend>`.
- Write labels for the "on" state: "Mute all notifications". Avoid "Don't show…".
- Don't show on and off by color alone. The knob's position or a check mark should make it clear.
- Preselect a radio button when there's a safe default. Never preselect consent or paid extras.
- When options run past 10 or so, add search to the dropdown.
- A segmented control that swaps panels is a set of tabs. One that filters a view can be a radio group. Use the matching roles.
- On phones, a segmented control must fit in one line. If it doesn't, use a dropdown.
- Confirm a switch with serious effects, such as making something public.
- If a row has a second action, such as "Edit", keep it outside the label.

## Checklist

- [ ] Switches apply at once, and checkboxes wait for Save
- [ ] The number of options fits the control
- [ ] Parent checkboxes show the mixed state
- [ ] Pressing the text works
- [ ] Every group has a name
