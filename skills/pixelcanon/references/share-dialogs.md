# Share dialogs

- Applies to: share dialogs, invite flows, member and permission settings, public links

## Rules

Problem: sharing controls look like an ordinary form, so people expose private content without realizing it.

1. **Two sections:** list invited people under "People with access", and put link sharing under its own "General access" heading. Don't mix them in one list.
2. **Visible roles:** show a role control on every person's row, such as Viewer, Commenter or Editor. Show the owner's role as locked.
3. **Primary action:** make "Copy link" the primary button and "Send" the secondary one. Confirm with a short "Link copied" message.
4. **Pending invites:** give them their own look, with the email address, a "Pending" label, when the invite was sent, and a "Resend" action.
5. **Public access warning:** when the link is public, change the row to amber and say who can open it, for example "Anyone on the internet with this link can view".

| State | Mistake | Fix |
|---|---|---|
| Link sharing | A toggle in the middle of the people list | Its own section below the list |
| Person | Name only | Name, email and role |
| Invite not accepted | Shown like a member, with a role | Email, "Pending", sent date, "Resend" |
| Link off | "Anyone with the link" and no detail | "Only invited people can open" |
| Link on | Gray toggle, "Link sharing is on" | Amber row that says who can open it and what they can do |

## Implementation notes

- Keep links private by default. Turning on public access must be a deliberate action.
- Enforce every role and link setting on the server. The dialog only displays them.
- Don't rely on amber alone. Use an icon and text as well, and check the text contrast.
- If inviting by email is the main task, "Send" can become primary once an address is entered.
- Let owners revoke a pending invite, remove a person and reset the link. Offer expiry dates for sensitive content.
- Announce role changes and "Link copied" to screen readers with `role="status"`.
- If the workspace blocks public links, disable the control and explain why.

## Checklist

- [ ] People and link access are in separate, labeled sections
- [ ] Every person shows a role, and the owner's is locked
- [ ] "Copy link" is primary and confirms when it works
- [ ] Pending invites can't be mistaken for members
- [ ] A public link has a warning style and says who can open it
