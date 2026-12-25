# Dense tools

- Applies to: issue trackers, admin tools, inboxes, apps people use all day with a mouse and keyboard

## Rules

Problem: large rows, colored tags everywhere and slow animation make a daily tool feel like a demo.

1. **Dense on purpose:** 13px text in 32px rows, all the same height, with letter spacing of about -0.01em.
2. **Lines, not shadows:** separate areas with a 1px line at 8% and small steps in surface color.
3. **One color:** keep the brand color for the main action and selection. Show status with icons in gray, and use color only where someone must act.
4. **Answer at once:** hover changes take 80ms and everything else 150ms at most, with no bounce. Every common action has a key.
5. **Exact alignment:** a 4px grid, 16px icons centered on the text, text on the left and dates or numbers on the right.

| Part | Mistake | Fix |
|---|---|---|
| Rows | 52px, so 8 fit on the screen | 32px, so 14 fit |
| Tags | 7 bright colors | Gray, with one accent |
| Hover | A shadow and a 300ms movement | A surface change in 80ms |
| Create | Only a button | The button and the `C` key |

## How this fits with other topics

- This is the Dense setting from [table-density.md](table-density.md). Start with it only when people use the tool for hours with a mouse. Otherwise start with Compact and offer Dense.
- **Status:** gray icons suit lists where most items are normal. When status is what people scan for, use [status-badges.md](status-badges.md).
- For the command menu, see [command-palettes.md](command-palettes.md). For focus and empty space, [empty-space.md](empty-space.md) allows less in dense tools.

## Implementation notes

- Dense isn't cramped. Keep clear groups, one main action and readable contrast: 4.5:1 for gray text too.
- 13px is small. Let people choose a larger setting, and make sure the layout works at 200% zoom.
- Rows need a target of at least 24px, and about 44px on touch.
- Different icon shapes must carry the status, since the color doesn't. Give each a name for screen readers.
- Show shortcuts in menus and tooltips. Turn single-key shortcuts off while people type, and let people disable them.
- Selection needs more than a slightly lighter row. Add an accent bar or a check mark.
- Animate `opacity` and `transform` only, and remove movement under `prefers-reduced-motion`.
- Show changes before the server replies, when that's safe. See [instant-feedback.md](instant-feedback.md).

## Checklist

- [ ] Rows have one height and stay readable
- [ ] No shadows, except on things that float
- [ ] One accent color, and status works without color
- [ ] Nothing takes longer than 150ms to respond
- [ ] Common actions have visible shortcuts
