# Disabled buttons

- Applies to: submit buttons in forms, actions people can't use yet, loading buttons

## Rules

Problem: a gray button gives no reason. The keyboard skips it, a tooltip on it often never appears, and people don't know what's missing.

1. **Keep it enabled and explain:** when people press it, show what's missing, mark those fields and move focus to the first one.
2. **Same protection, no dead end:** nothing is sent until the form is valid.
3. **Fix one, go to the next:** remove each message as soon as its field is right.
4. **Busy isn't disabled:** while it works, keep the button in place with its focus, show "Creating…" and ignore more presses.

| Situation | Do |
|---|---|
| Form not complete | Enabled button, check on press |
| Request running | `aria-disabled="true"`, a spinner and text |
| No permission, or limit reached | Say why beside it, and who can help |
| Action never applies here | Leave it out |

| Part | Mistake | Fix |
|---|---|---|
| Create project | Gray until every field is right | Always active, and points to "Region: pick one" |
| Reason | A tooltip on the disabled button | Text beside the button |
| Loading | `disabled`, so focus is lost | Keeps focus and says "Creating…" |

## How this fits with other topics

- This is the longer version of rule 6 in [buttons.md](buttons.md): prefer an enabled button, and if you must disable one, say why.
- For error messages and the summary, see [text-inputs.md](text-inputs.md). For payments, see [submit-once.md](submit-once.md).

## Implementation notes

- A button with the `disabled` attribute can't get focus and gives no click events. Use `aria-disabled="true"` when people should be able to find it, connect the reason with `aria-describedby`, and block the action in code.
- `aria-disabled` changes nothing by itself. Test Enter, Space and clicks, and submitting the form with Enter.
- WCAG doesn't require contrast for disabled controls, but an unreadable label still helps nobody. Aim for 4.5:1 on the label, since people need to know what the button would do.
- Mark missing fields with text and an icon, not only a color.
- Announce "Creating project" and the result with a status message. `aria-busy` alone usually isn't read out.
- Disabling is reasonable when the reason is obvious and beside it, such as Send with an empty message, or Undo with nothing to undo.
- For long or risky forms, a short list of what's left helps before people press: "2 things left: region, terms".
- Don't check fields people haven't reached yet until they press the button.

## Checklist

- [ ] Pressing the button always leads somewhere
- [ ] Focus goes to the first problem
- [ ] Any disabled control has a visible reason
- [ ] Focus stays on the button while it works
- [ ] It works the same with a keyboard and a screen reader
