# Usage guide

The examples use `/pixelcanon`, the command for a manual install. If you installed the plugin, type `/pixelcanon:pixelcanon` instead.

## Two ways to use the skill

**Automatically.** Ask for UI work as usual. Claude loads the skill when your request matches it:

```text
Build a settings page with profile, notifications and billing sections
```

**Directly.** Type its name, then what you want. Use this when you want to be sure it's used:

```text
/pixelcanon review src/pages/Settings.tsx
```

Claude reads the topic files your task needs, not all of them.

## Build something new

Name the component, the framework and any limits:

```text
/pixelcanon build a toast component in React and Tailwind, using our existing color tokens
```

```text
/pixelcanon create a sign-up form with name, email and password. Mobile first.
```

## Review existing UI

A review reports problems and doesn't change your code:

```text
/pixelcanon review the dashboard and list what to fix
```

Each issue gives the location, rule, current value and suggested value. For example:

| Location | Rule | Now | Suggested |
|---|---|---|---|
| `SignupForm.tsx:24` | Label spacing | 16px above and below | 24px above, 8px below |
| `Menu.css:8` | One light source | `-4px 6px 10px` | `0 12px 24px` |

You can also attach a screenshot. Values read from an image are estimates, so point Claude to the code when you need exact ones.

## Fix what the review found

Ask in the same session:

```text
Fix the label spacing and shadow issues. Leave the rest.
```

Fixing one topic at a time keeps each change easy to check.

## Focus on one topic

| You want to check | Ask |
|---|---|
| Spacing | `/pixelcanon list every off-scale gap and suggest the nearest step` |
| Spacing in forms | `/pixelcanon check our forms for label and button spacing` |
| Inputs | `/pixelcanon review our inputs for labels, focus, errors and mobile keyboards` |
| Shadows | `/pixelcanon find every box-shadow and map it to card, menu or dialog` |
| Icons | `/pixelcanon check for mixed icon sets and stroke widths` |
| Alignment | `/pixelcanon count the left edges on the profile page` |
| Color | `/pixelcanon count the accent elements on each screen and suggest what to make neutral` |
| Balance | `/pixelcanon check whether the dashboard looks lopsided or top-heavy` |
| Tables | `/pixelcanon check column alignment and lines in our tables` |
| Status | `/pixelcanon make our status badges readable at a glance` |
| Density | `/pixelcanon add Comfortable, Compact and Dense presets to our tables` |
| Toasts | `/pixelcanon audit our toasts for timing, stacking and accessibility` |
| Slow actions | `/pixelcanon find taps that wait for the server and could update at once` |
| Borders | `/pixelcanon find borders we can replace with space or background` |
| Sharing | `/pixelcanon review our share dialog for unclear access and roles` |
| Team settings | `/pixelcanon review our members page for invites, seats and roles` |
| Consistency | `/pixelcanon find font sizes, gaps and grays that are almost the same` |
| Typography | `/pixelcanon map our font sizes and weights to one type scale` |
| Text | `/pixelcanon check line length and headings on the blog template` |

## Use it with your own design system

Your design system comes before these rules. Tell Claude where it is, in the request or in your project's `CLAUDE.md`:

```markdown
## Design

- Our tokens are in `src/styles/tokens.css`. Use them for all colors, spacing and shadows.
- For UI work, use the pixelcanon skill. Our tokens win when they conflict.
```

To make an exception to a rule, add it in the same place:

```markdown
- Our data tables use vertical lines on purpose. Don't flag them.
```

## Turn off automatic use

With a manual install, you can use the skill only when you type its name. Add this to `~/.claude/settings.json`:

```json
{
  "skillOverrides": {
    "pixelcanon": "user-invocable-only"
  }
}
```

Use `"off"` to disable it completely. If you installed the plugin, turn it off with `claude plugin disable pixelcanon@pixelcanon`.

## Limits

- The rules are good defaults, not laws. Break one when you have a reason.
- The skill doesn't replace testing with real users, or an accessibility audit.
- Claude can make mistakes. Check the result in a browser, at several screen sizes and in dark mode.
