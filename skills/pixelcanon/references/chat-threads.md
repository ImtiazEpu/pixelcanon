# Chat threads

- Applies to: team chat, messaging, comments, support conversations

## Rules

Problem: an avatar, a name and a time on every message make a short conversation look long and noisy.

1. **One avatar per group:** join messages from the same person sent within 2 minutes. Use 4px inside a group and 16px between groups.
2. **Dates as dividers, times on demand:** add a divider when the day changes, and show the exact time on hover or focus.
3. **Your message appears at once:** add it to the list as soon as people press Send. If it fails, show "Not sent" and Retry on that message.
4. **The list never jumps:** follow new messages only when people are at the bottom. If they've scrolled up, show "3 new messages" instead.
5. **Typing appears where the message will be:** put the dots in the thread, so the real message replaces them without moving anything.
6. **The text box grows to 5 lines,** then scrolls. Attachments sit above the text.

| Part | Mistake | Fix |
|---|---|---|
| Three messages in a row | Three avatars | One avatar and name |
| Time | On every line | A day divider, and the exact time on hover |
| New message while reading | The list scrolls away | A button that goes to the newest |
| Failed message | A toast that disappears | Retry on the message |

## How this fits with other topics

- For the text box, see [prompt-inputs.md](prompt-inputs.md). For audio, see [voice-messages.md](voice-messages.md).
- For sending before the server replies, see [instant-feedback.md](instant-feedback.md). For avatars, see [avatars.md](avatars.md).

## Implementation notes

- Show the time in the group's header, so it's there without hover. On touch, show exact times after a tap.
- Start a new group after a day change, a system message or a reply to someone else.
- Mark where unread messages begin, and open the thread there.
- When older messages load at the top, keep the visible message in place. `overflow-anchor` helps, but Safari needs a check.
- Give each message an ID on the device before sending, so a retry can't create it twice and the order stays right.
- Set image sizes in advance, so loading images don't push the list.
- Use `role="log"` for new messages, and don't announce every typing signal.
- Actions such as Reply and React must also work by keyboard and touch, not only on hover.
- For more than two people typing, write "Several people are typing".
- Very long threads should render only the visible part. Check that browser search still works, or offer your own.

## Checklist

- [ ] Messages are grouped by person and time
- [ ] The day is clear, and exact times are available
- [ ] Sent messages appear at once, and failures stay on the message
- [ ] Reading older messages is never interrupted
- [ ] The text box has a maximum height
