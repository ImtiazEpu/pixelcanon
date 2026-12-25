# Calendars

- Applies to: week and day views, scheduling, booking calendars

## Rules

Problem: a full week becomes a wall of solid blocks, where events cover each other and nobody can see what's next.

1. **Open at now:** scroll to the current time and mark it with a line. Don't open at midnight.
2. **A stripe, not a fill:** use a 3px stripe in the calendar's color and the same color at about 10% behind the text.
3. **Events at the same time sit side by side:** two get half the width each, and three get a third. Never hide one behind another.
4. **Height is duration:** use 60px for an hour. Short events keep at least one readable line.
5. **Drag to create, snap to 15 minutes:** drawing on the grid makes an event, and dragging its bottom edge changes the length.
6. **All-day events stay in a fixed row** above the grid, while the hours scroll.

| Part | Mistake | Fix |
|---|---|---|
| First view | Midnight at the top | The current hour, with a line |
| Colors | Solid teal, orange and purple blocks | Stripe and tint |
| Overlap | "+2 more" on top of an event | Equal columns |
| Trip of 3 days | A block over every hour | One bar in the all-day row |

## How this fits with other topics

- Text on the tint needs 4.5:1. See [color-contrast.md](color-contrast.md).
- For the event form, use a drawer or sheet from [sheets-dialogs.md](sheets-dialogs.md).

## Implementation notes

- Keep names and times readable first. In narrow columns, show the title, and leave the time for the details.
- When more than about 4 events overlap, columns get too thin. Show the first ones and an honest "+3" that opens a list.
- An event shorter than 30 minutes at this scale gets a minimum height, so it can look longer than it is. Keep the time in the text.
- Dragging needs an alternative: a "New event" button and time fields. Arrow keys move between slots.
- Don't rely on color alone. Name the calendar in the details, and use an outline or pattern for events people haven't accepted.
- Store times with their time zone. Show the zone when it isn't the viewer's own, and test days when clocks change.
- Follow the user's settings for the first day of the week and the 12 or 24-hour clock.
- Fade past events slightly, and mark today's column.
- Show working hours with a slightly different background, and still allow events outside them.
- On phones, show one day or three, or a list. Seven columns don't fit.
- After a drag, offer Undo, and ask before sending updates to guests.

## Checklist

- [ ] The view opens at the current time with a line
- [ ] Overlapping events are all visible
- [ ] Short events are readable
- [ ] All-day events stay in their own row
- [ ] Events can be made and moved without dragging
