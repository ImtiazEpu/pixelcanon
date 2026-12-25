# First run and onboarding

- Applies to: the first visit after sign-up, welcome screens, product tours, setup checklists, tips

## Rules

Problem: a tour explains the product before people have a reason to care, so most of them skip it.

1. **One question, then the app:** ask only what changes the first screen, such as "What are you saving for?".
2. **A checklist that has started:** open with a short list where a step they really finished, such as creating the account, is already checked: 1 of 3.
3. **An empty state with one button:** say what will appear here, and offer one action, such as "Create your first budget".
4. **One tip at a time:** place it beside the control it explains, at the moment it's useful, with a "Got it" button.
5. **Skip, and come back:** keep Skip in the same corner on every step, and keep the progress for later.

| Part | Mistake | Fix |
|---|---|---|
| Welcome | Three slides about features | One question, or straight to the app |
| Questions | Role, company size and "How did you hear about us?" | Ask later, or not at all |
| Checklist | Starts at 0 of 3 | Starts at 1 of 3, with the account step done |
| Empty list | "No data yet" | "Budgets show up here" and one button |
| Tips | Five in a row | One, next to the button |

## How this fits with other topics

- For other empty states, see [screen-states.md](screen-states.md). For new documents, see [blank-pages.md](blank-pages.md).
- For Skip and the main button side by side, see [buttons.md](buttons.md).

## Implementation notes

- Decide on the one action that shows the product's value, such as a first budget. Every step should lead there.
- Check only steps that really happened. A made-up head start is misleading.
- Use the answer at once: if someone saves for a trip, suggest a trip budget. If the answer changes nothing, don't ask.
- Keep the checklist to 3 to 5 steps with an honest time, such as "about 2 minutes". Each step opens the real screen.
- Mark steps done when people do them another way. Let people hide the list, and remove it when it's finished.
- Save progress to the account, not only the device.
- Ask for notifications, contacts or location when a feature needs them, not on the first screen.
- Legal consent and security steps can't be skipped. Say why they're needed.
- Tips need keyboard access and Escape to close, and must not cover the control they explain. Don't show a tip again after it's dismissed.
- Example data can help people explore. Label it clearly and make it easy to delete.
- Measure how many people reach the first useful action, not how many finish the tour.

## Checklist

- [ ] At most one question before the app opens
- [ ] The checklist starts with a step that was really done
- [ ] Empty screens have one clear action
- [ ] Only one tip shows at a time
- [ ] Skip stays in one place, and progress is kept
