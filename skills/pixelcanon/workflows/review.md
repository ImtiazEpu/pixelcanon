# Review

Check only the UI that changed, before it's merged. **Read only: don't change any file.**

## Steps

1. **Find the changes.** Use the branch, commit or pull request the user named. Otherwise, compare the current branch with the default branch, and include uncommitted changes. If nothing in the UI changed, say so and stop.
2. **Read the changed lines and their surroundings.** A new gap can only be judged against the gaps next to it.
3. **Choose topics** from the Topics table in `SKILL.md` that match the change, and read only those.
4. **Compare with the project first.** Does the change use existing tokens and components, or add a new value beside an old one?
5. **Check what's missing**, not only what's there: states, labels, focus, small screens and dark mode.
6. **Separate new from old.** Report problems this change adds or makes worse. Mention existing problems in one line at most.

## Report

Start with a verdict: **Ready**, **Ready after small fixes**, or **Needs changes**. Then list the findings with the severity levels from `audit.md`:

- `Blocker` **`Menu.tsx:41`**: the icon button has no accessible name. Add `aria-label="More options"`.
- `Minor` **`Card.css:12`**: 14px gap beside 16px gaps. Use `--space-4`.

Give a specific fix for each one. Skip praise and personal taste. If there are no problems, say that in one line, and list what you checked.
