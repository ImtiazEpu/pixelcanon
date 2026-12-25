# Team members pages

- Applies to: member lists, team and workspace settings, invites, seats, roles

## Rules

Problem: member pages often hide what admins need most, such as stale invites, seat limits and paid seats nobody uses.

1. **Pending invites apart:** put them in their own section with a count, how long ago each was sent, and a Resend button.
2. **Seats beside Invite:** show the seat count next to the invite button, such as "8 of 10 seats". Update it as addresses are added, before anyone hits the limit.
3. **Explain each role:** add one line under every role that says what it can do.
4. **Relative activity:** show "2 hours ago" or "3 months ago" instead of a date. Highlight paid seats that haven't been used for a long time.
5. **Remove in the row menu:** keep it out of the row itself, and confirm it. Say what happens to the person's work and who receives it.
6. **Invites expire:** set a limit, such as 7 days. Show the time left, and offer Resend once an invite has expired.
7. **Protect the last owner:** lock their role and explain why, for example "You're the only owner. Transfer ownership first."

| Part | Mistake | Fix |
|---|---|---|
| Invite sent 6 days ago | No action | Resend button |
| Seat limit | An error after pressing Invite | A live count beside the button |
| Role menu | Names only | "Admin: members and settings, no billing" |
| Last active | `2026-08-21` | "3 months ago", with a "Paid seat" label |
| Remove | A red button on every row | Row menu, then "Remove and transfer" |
| Old invite link | Still active after 94 days | Expired, with Resend |

## How this fits with other topics

- **Share dialogs:** a short pending list can stay among the people in a dialog, as in [share-dialogs.md](share-dialogs.md). On a full members page, give it its own section.
- **Long member lists:** see [table-density.md](table-density.md). For member photos and initials, see [avatars.md](avatars.md).

## Implementation notes

- Enforce seat limits, expiry, roles and the last-owner rule on the server. The page only explains them.
- Resending should create a new link and cancel the old one. Let admins cancel a pending invite too.
- When no seats are left, keep the button usable and offer the next step, such as adding seats. State the cost before charging.
- Give the exact date and time as well as the relative one, in a `time` element and a tooltip that also works with the keyboard.
- Don't disable the last owner's role control without a visible reason. A tooltip alone doesn't work on touch.
- Decide what "active" means, and don't show activity to people who shouldn't see it.
- Name the action on the confirm button. When removal can't be undone, say so and use the destructive style.

## Checklist

- [ ] Pending invites have their own section, with age and Resend
- [ ] The seat count is visible beside Invite, before the limit
- [ ] Every role has a one-line explanation
- [ ] Inactive paid seats are easy to spot
- [ ] Removing someone asks for confirmation and says where their work goes
- [ ] Invites expire
- [ ] The last owner can't be removed or demoted
