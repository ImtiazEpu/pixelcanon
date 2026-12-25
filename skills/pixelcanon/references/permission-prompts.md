# Permission prompts

- Applies to: notifications, camera, microphone, location, contacts, in mobile apps and on the web

## Rules

Problem: a system prompt at launch asks before people know why, and after a "no" the app may not be able to ask again.

1. **Ask after the action:** wait until people do something that needs it. Someone sets a reminder for 8 pm, and then you ask about notifications.
2. **Explain first, in your own words:** a short card before the system prompt says why you're asking.
3. **Say what they get:** "Get a reminder at 8 pm" works better than "We'd like to send you notifications".
4. **Offer a way back:** when permission is off, say so where it matters, with a button that opens Settings.
5. **One at a time:** ask for the camera when someone taps Scan, not for three things at launch.

| Part | Mistake | Fix |
|---|---|---|
| Timing | On the welcome screen | Right after the first reminder is saved |
| Text | "Stay up to date" | "Drink water, every evening at 8" |
| Denied | "Notifications are off", and nothing else | The same, with "Open Settings" |
| Several permissions | Three prompts in a row | Each one when its feature is used |

## Research check

- On iOS, the system prompt appears once for each permission. On Android 11 and later, tapping "Don't allow" twice stops further prompts.
- Apple has a rule about the card before the prompt for camera, microphone, location, contacts, calendar and tracking. Its [guidelines](https://developer.apple.com/design/human-interface-guidelines/privacy) ask for a single button that opens the system prompt, named something like "Continue", with no way to cancel. Apps have been rejected for a "Not now" button there.

## How this fits with other topics

- Don't ask during onboarding unless a step needs it. See [first-run.md](first-run.md).
- For the button and its label, see [buttons.md](buttons.md).

## Implementation notes

- For those protected features on iOS, often skip the card: let people tap "Scan", and put the reason in the purpose text of the system prompt.
- For notifications, an offer such as "Get a reminder at 8 pm" with "Turn on" and "Not now" is an ordinary feature choice. Show the system prompt only after "Turn on". Check the current store rules before you ship.
- Never copy the look of the system prompt, and don't name your own button "Allow".
- After "Not now", don't ask again on every visit. Wait until people use the feature again.
- Make the feature work without permission where you can: type the code instead of scanning, or enter a city instead of using location.
- On the web, ask only after a click. Browsers can block or hide prompts that appear on load.
- Check the permission again when people return from Settings, and update the screen.
- Ask for the least you need, such as approximate location or selected photos.

## Checklist

- [ ] No permission is requested at launch
- [ ] Each request follows an action that needs it
- [ ] The text names a concrete benefit
- [ ] A denied permission has a way to Settings, and an alternative
- [ ] The card before an iOS prompt follows Apple's rules
