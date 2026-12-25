# Prompt inputs

- Applies to: AI chat boxes, message composers, comment boxes with attachments

## Rules

Problem: a prompt box looks simple, but it feels cheap when its states are missing.

1. **A focus ring, not a border swap:** put a clear ring around the whole box, because the text field and toolbar act as one control.
2. **Send wakes up with content:** keep it quiet while the box is empty, and use the accent when there's something to send.
3. **Grow with the text:** the box gets taller as people type, and the toolbar stays at the bottom.
4. **Upload in place:** show each file as a chip inside the box, with its progress and then its size. Don't open a dialog.
5. **Send becomes Stop:** while the answer is being written, the same button in the same place stops it.

| State | What changes |
|---|---|
| Empty | Placeholder, quiet Send, a few suggestions above |
| Focused | A ring around the box |
| Typing | Active Send, and the box grows |
| Attaching | A chip with progress, then name and size |
| Answering | Stop replaces Send |

## How this fits with other topics

- For ring size, see [text-inputs.md](text-inputs.md). For the button states, see [buttons.md](buttons.md).
- For keeping the toolbar short, see [toolbars.md](toolbars.md). For suggestions that disappear, see [blank-pages.md](blank-pages.md).

## Implementation notes

- Use a real `<textarea>` with a label. `field-sizing: content` can grow it, with a script as a fallback for browsers without it.
- Stop growing at about 40% of the screen height for long prompts, or at 5 lines in a chat, and then scroll inside the box.
- Enter sends and Shift+Enter adds a line on desktop. On phones, Enter adds a line. Don't send while an input method is composing, as in Bangla, Japanese or Chinese: check `event.isComposing`.
- Keep the text if sending fails, and save a draft if people leave.
- Stop keeps the part that was already written, and says it was stopped.
- Prevent accidental double presses: when Send turns into Stop, ignore presses for a short moment.
- Let people type the next message while an answer is being written.
- Files need a remove button, limits stated before people hit them, and an error on the chip itself. Support paste and drag as well as the button. Block sending until uploads finish, and say why.
- Name icon buttons, and change the accessible name when Send becomes Stop.
- Announce when an answer starts and finishes. Don't read every word as it arrives.
- Keep the box above the phone keyboard and the safe area.

## Checklist

- [ ] The whole box shows focus
- [ ] Send looks different when there's nothing to send
- [ ] The toolbar doesn't move out of place as the box grows
- [ ] Uploads show progress, errors and a remove button in the box
- [ ] Answers can be stopped, and text is never lost
