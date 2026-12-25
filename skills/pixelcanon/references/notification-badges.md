# Notification badges

- Applies to: unread counts, dots on icons, navigation badges, app icon badges

## Rules

Problem: when every item has a red number that never goes away, people learn to ignore all of them.

1. **Cap the count:** show "99+" above 99, so the badge has a known maximum width.
2. **Pin it to the corner:** the icon never moves. The badge grows toward the icon as the number gets longer.
3. **A count isn't a status:** a number asks people to act and can be cleared. A dot such as "online" only describes a state.
4. **One signal per row:** show a dot or a number, never both.
5. **Clear it when it's seen:** opening the item or list removes the badge at once.
6. **Roll to the new number:** go from 4 to 5 without passing through 0 or blinking.
7. **Badge only what needs the person:** mentions, yes. Promotions and product news, no.

| Signal | Answers | Clears when |
|---|---|---|
| Number | How many need me? | People open them |
| Accent dot | Is anything new? | People look |
| Status dot | What state is it in? | The state changes |

| Part | Mistake | Fix |
|---|---|---|
| Large count | "1245" pushes the menu | "99+" |
| Row | A dot and a "3" | "3" |
| After reading | "12" stays | Gone at once, on every device |
| Menu | Badges on all five items | Only on Mentions |

## How this fits with other topics

- For labels such as Paid or Failed, see [status-badges.md](status-badges.md). For online dots, see [avatars.md](avatars.md).
- For asking to send notifications, see [permission-prompts.md](permission-prompts.md).

## Implementation notes

- Position the badge with `position: absolute` on the icon's wrapper. Fix the edge away from the icon, so the badge grows inward.
- Use a minimum width equal to the height, such as 18px, equal-width digits and small side padding.
- White text needs 4.5:1 on the badge. `#DC2626` reaches 4.8:1, while `#EF4444` reaches only 3.8:1.
- Add a 2px ring in the background color, so the badge stands out from the icon.
- Put the count in the control's name: "Notifications, 5 unread". Use the real number, or "more than 99".
- Announce new counts politely, and group quick changes. Don't announce every one.
- Decide what "seen" means. For a list, opening it can clear the count while each item stays unread until it's read.
- Let people mark all as read, and choose what gets a badge.
- Remove the badge at 0. Don't show "0".
- Keep the count the same in the app, the browser tab and the app icon.
- Skip the rolling movement under `prefers-reduced-motion`.

## Checklist

- [ ] Counts stop at 99+ and never move the icon
- [ ] Each row has one signal
- [ ] Badges clear as soon as items are seen
- [ ] Only things that need the person have a badge
- [ ] Screen readers hear the count
