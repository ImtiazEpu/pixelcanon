# Voice messages

- Applies to: hold-to-record buttons, voice notes in chat, audio playback

## Rules

Problem: a thumb covers the record button, so people can't tell if it's recording, and one slip sends or deletes the message.

1. **Feedback outside the thumb:** when people press, the button grows past the finger and a timer starts, both at once.
2. **A clear cancel line:** sliding past it turns letting go into "delete". Show that change before people let go.
3. **Slide up to lock:** long messages continue without holding. Show Stop and Send buttons.
4. **A live waveform:** a flat line shows that the microphone hears nothing. After 2 seconds of silence, say so.
5. **Playback people can move through:** drag along the waveform, see the time left, and change the speed.

| Part | Mistake | Fix |
|---|---|---|
| Press | A color change under the finger | A larger button and a running timer |
| Cancel | Deletes with no warning | A line, then a trash icon, then delete on release |
| Long message | Thumb held for a minute | Lock, with Stop and Send |
| Silence | A silent message is sent | "No sound for 2 seconds. Your mic looks muted." |

## How this fits with other topics

- Ask for the microphone at the first press. See [permission-prompts.md](permission-prompts.md).
- For the text field beside it, see [prompt-inputs.md](prompt-inputs.md).

## Implementation notes

- Holding and sliding need alternatives, for keyboards, screen readers and people who can't hold. Let one tap start recording, with visible Stop, Delete and Send buttons.
- Treat a very short press as a tap, not as a message. Start recording or show a hint, but never send half a second of silence.
- Add a light vibration at start, lock and cancel where the device supports it.
- If a call or another app interrupts, stop and keep the recording as a draft.
- Offer Undo for a short time after deleting.
- Show that recording is on for as long as it is, and stop the microphone at once when it ends.
- Announce "Recording", "Locked" and "Deleted" to screen readers.
- Keep long pauses possible. The silence message is a hint and doesn't stop the recording.
- Offer a transcript for people who can't listen. Say that it's automatic, and let people correct it.
- Make the playback position a real slider, with arrow keys and a time as its value.
- Turn off large movements under `prefers-reduced-motion`.

## Checklist

- [ ] Recording is visible around the finger
- [ ] Crossing the cancel line changes what letting go does, and shows it
- [ ] Recording works without holding or sliding
- [ ] Silence is noticed and explained
- [ ] Playback can be moved, sped up and read as text
