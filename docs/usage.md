# Usage guide

The examples use the commands for a manual install, such as `/pixelcanon audit`. With the plugin, type `/pixelcanon:audit`, `/pixelcanon:design`, `/pixelcanon:review` or `/pixelcanon:restyle`, and `/pixelcanon:pixelcanon` for anything else.

## The four commands

| Command | What it does | What you get |
|---|---|---|
| `audit` | Checks existing UI against the matching topics | A ranked table: blocker, major, minor. No files changed |
| `design` | Reads your project, asks at most three questions, shows a plan, then builds | A plan, then a screen with all its states |
| `review` | Checks only the UI you changed | A verdict and specific fixes. No files changed |
| `restyle` | Improves spacing, type, color and depth | A list of changes, then a before and after table |

### Audit

```text
/pixelcanon audit the dashboard
```

| Severity | Location | Problem | Now | Suggested | Topic |
|---|---|---|---|---|---|
| Major | `SignupForm.tsx:24` | Error shows while typing | `onChange` | Validate on blur | text-inputs |
| Minor | `Menu.css:8` | Shadow falls sideways | `-4px 6px 10px` | Menu shadow token | shadows |

You can attach a screenshot too. Values read from an image are estimates, so point Claude to the code when you need exact ones.

Then fix what you agree with, one topic at a time:

```text
Fix the blockers and the shadow issues. Leave the rest.
```

### Design

Name the screen, who uses it and any limits:

```text
/pixelcanon design a sign-up form with name, email and password. Mobile first.
```

For a new screen, Claude shows a plan and waits for your answer. Small components are built right away.

### Review

Run it before you open or merge a pull request. With nothing after the command, it compares your branch with the default branch:

```text
/pixelcanon review
```

### Restyle

```text
/pixelcanon restyle the settings page
```

It keeps logic, copy and brand colors as they are. Anything that needs a bigger change is listed under "Not changed".

## Without a command

Ask for UI work as usual, and Claude loads the skill when your request matches it:

```text
Build a settings page with profile, notifications and billing sections
```

Or type `/pixelcanon` with a question. Claude reads only the topics your task needs.

## Focus on one topic

| You want to check | Ask |
|---|---|
| Spacing | `/pixelcanon list every off-scale gap and suggest the nearest step` |
| Spacing in forms | `/pixelcanon check our forms for label and button spacing` |
| Inputs | `/pixelcanon review our inputs for labels, focus, errors and mobile keyboards` |
| Shadows | `/pixelcanon find every box-shadow and map it to card, menu or dialog` |
| Font choice | `/pixelcanon suggest three fonts for this product and explain why` |
| Buttons | `/pixelcanon check every state of the Button component` |
| Toolbars | `/pixelcanon simplify the editor toolbar and suggest what goes under More` |
| Design tokens | `/pixelcanon replace the hardcoded colors and gaps with tokens` |
| Icons | `/pixelcanon check for mixed icon sets and stroke widths` |
| Alignment | `/pixelcanon count the left edges on the profile page` |
| Color | `/pixelcanon count the accent elements on each screen and suggest what to make neutral` |
| States | `/pixelcanon list the screens that have no empty or error state` |
| Mobile | `/pixelcanon check the dashboard at 320px wide` |
| Contrast | `/pixelcanon calculate the contrast of every gray text color` |
| Gradients | `/pixelcanon fix the gray middle in the hero gradient` |
| Skeletons | `/pixelcanon replace the feed spinner with a matching skeleton` |
| Overview cards | `/pixelcanon calm down the projects grid` |
| Money screens | `/pixelcanon add a review step to the send money flow` |
| UI fonts | `/pixelcanon compare Inter, Geist and Manrope for this dashboard` |
| Billing pages | `/pixelcanon review the billing page, including canceling` |
| Blank pages | `/pixelcanon improve the new document screen` |
| Search and filters | `/pixelcanon add a live result count to the filter button` |
| First run | `/pixelcanon replace the product tour with a setup checklist` |
| Permission prompts | `/pixelcanon plan when to ask for notifications` |
| Charts | `/pixelcanon check the dashboard charts for misleading axes` |
| Tree views | `/pixelcanon make the folder tree work with the keyboard` |
| Prompt inputs | `/pixelcanon add the missing states to the chat box` |
| Checkout | `/pixelcanon review the checkout form` |
| Voice messages | `/pixelcanon add a voice note button with cancel and lock` |
| Command palettes | `/pixelcanon make the Cmd+K menu feel instant` |
| Selection controls | `/pixelcanon check that every settings control matches what it does` |
| Sheets and dialogs | `/pixelcanon decide between a dialog, sheet and drawer for editing` |
| View transitions | `/pixelcanon animate the card into the detail page without a library` |
| Success states | `/pixelcanon rewrite the confirmation screen after sending an invoice` |
| Kanban boards | `/pixelcanon improve drag and drop on the task board` |
| Cards | `/pixelcanon find nested cards and settings that shouldn't be cards` |
| Pricing pages | `/pixelcanon make the plans easier to compare` |
| Calendars | `/pixelcanon fix overlapping events in the week view` |
| Chat threads | `/pixelcanon group messages and stop the list from jumping` |
| Landing pages | `/pixelcanon make this landing page look less generic` |
| Dense tools | `/pixelcanon make this admin tool denser without losing clarity` |
| Dashboards | `/pixelcanon make this dashboard look less generic` |
| Data tables | `/pixelcanon fix alignment, empty cells and row actions in this table` |
| Tables on phones | `/pixelcanon rebuild this table for phones` |
| Corner radius | `/pixelcanon fix the nested corners on these cards` |
| Notification badges | `/pixelcanon decide which menu items deserve a badge` |
| Number formatting | `/pixelcanon fix how numbers and dates are shown in this table` |
| Submit once | `/pixelcanon make sure a double tap can't charge twice` |
| Copy buttons | `/pixelcanon check that every copy button handles failure` |
| Scroll position | `/pixelcanon keep the place in the feed when people go back` |
| Resizable panels | `/pixelcanon make the sidebar divider safe to drag` |
| Pull to refresh | `/pixelcanon review the pull to refresh gesture in the inbox` |
| Bulk actions | `/pixelcanon make select all and bulk delete safer` |
| Disabled buttons | `/pixelcanon find disabled buttons that don't explain why` |
| Hover and touch | `/pixelcanon find actions that only appear on hover` |
| Long content | `/pixelcanon test this list with very long names and links` |
| Settings pages | `/pixelcanon reorganize our settings page` |
| Autosave | `/pixelcanon check that our autosave status is honest` |
| Inline editing | `/pixelcanon make the project title editable in place` |
| Destructive actions | `/pixelcanon review how we confirm deleting a project` |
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
