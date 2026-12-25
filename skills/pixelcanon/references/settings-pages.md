# Settings pages

- Applies to: account, app and workspace settings, preferences, dangerous actions such as deleting a workspace

## Rules

Problem: forty settings in one long list, some save by themselves and some don't, and Delete sits beside the rest.

1. **Two ways to save, clearly separate:** switches and preferences apply at once and show "Saved". Email, password and other account details need a Save button.
2. **Group by what people want to do:** Account, Notifications, Billing. Put rare settings under Advanced.
3. **Add a search:** filter while typing, mark the match and show which section it's in.
4. **Show what was changed:** mark settings that differ from the default, and give each its own reset.
5. **Keep dangerous actions apart:** at the end, in their own section, with more steps the more serious they are.

| Change | Save |
|---|---|
| Dark mode, sounds, compact view | At once, with "Saved" |
| Name, email, address | Save and Cancel, shown after the first change |
| Two-factor, password | Its own flow, with identity checked again |
| Delete workspace | Type its name to confirm |

| Part | Mistake | Fix |
|---|---|---|
| Structure | Groups follow the database | Groups follow people's tasks |
| Unsaved email | Leaving loses it without a word | "You have unsaved changes" |
| Reset | Only "Reset everything" | One reset per setting |
| Delete | A red button between two switches | Last, alone, and confirmed |

## How this fits with other topics

- For switches and checkboxes, see [selection-controls.md](selection-controls.md). A form with a Save button uses checkboxes, not switches.
- For members and roles, see [team-members.md](team-members.md). For deleting safely, see [destructive-actions.md](destructive-actions.md).
- For instant changes that fail, see [instant-feedback.md](instant-feedback.md).

## Implementation notes

- Never mix both ways of saving in one section, or people won't know if they need to press Save.
- "Saved" appears after the server confirms, beside the setting, and is announced with `role="status"`. If it fails, move the switch back and say why.
- For an email change, send a link to the new address and tell the old one. Keep the old email working until the new one is confirmed.
- Search should find other words for the same thing: "dark" finds Theme. If nothing matches, say so and offer help.
- Give each section and setting its own link, so help pages and support can point to it.
- Mark changed settings with text or an icon and a name, such as "Changed from default", not only a colored dot.
- If an administrator has locked a setting, show it with the reason.
- Before a permanent deletion, say exactly what will be lost and for whom, and offer an export. Consider a waiting time, such as 14 to 30 days, in which it can be restored.
- Typing the name is for rare, serious actions only. Allow pasting, and don't demand the exact capital letters unless they matter.
- Show red on the dangerous action itself, not on the whole page.
- On a phone, show the list of sections first, then one section per screen.
- With fewer than about 10 settings, one page without search is fine.

## Checklist

- [ ] It's clear which settings save by themselves
- [ ] Sections use people's words, and search finds other words too
- [ ] Changed settings are marked, and can be reset one by one
- [ ] Leaving with unsaved changes warns people
- [ ] Dangerous actions are last, separate, and say what will be lost
