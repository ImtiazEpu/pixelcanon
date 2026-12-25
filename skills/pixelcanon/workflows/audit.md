# Audit

Find design problems in existing UI and rank them. **Read only: don't change any file.**

## Steps

1. **Set the scope.** Use the path, page or component the user named. If they named nothing, list the main screens and audit the most used one or two. Say which you chose.
2. **Learn the project's system.** Look for `DESIGN.md`, `CLAUDE.md`, token files, a Tailwind config or theme, and shared components. Its rules come before PixelCanon's.
3. **Choose topics.** From the Topics table in `SKILL.md`, read only the files that match what's on the screen. Always include `color-contrast.md`, `screen-states.md` and `responsive-layouts.md` for a full screen.
4. **Check the code.** Go through each topic's checklist. Resolve classes and tokens to real values before you compare them.
5. **Look at the result** if you can run the app or have a screenshot. Check a phone width and dark mode too. If you can't, say the audit is from code only.
6. **Verify each finding.** Open the file again and confirm the line and value. Drop anything you can't point to, and anything the project does on purpose.

## Severity

| Level | Meaning | Examples |
|---|---|---|
| Blocker | Someone can't finish the task, or is misled | No label, unreadable contrast, no error state, public access not shown |
| Major | People can finish, but with effort or mistakes | Errors while typing, small touch targets, no clear main action |
| Minor | Looks inconsistent or careless | Off-scale gaps, near-duplicate sizes, extra borders |

## Report

Start with one sentence on the overall state, and what to fix first. Then one table, most severe first:

| Severity | Location | Problem | Now | Suggested | Topic |
|---|---|---|---|---|---|
| Major | `SignupForm.tsx:24` | Error shows while typing | `onChange` | Validate on blur | text-inputs |

- Combine repeats into one row with a count, such as "14 places".
- Keep it to about 15 rows. Say how many minor ones you left out.
- End with what you couldn't check. Don't invent a score.
- Offer to fix the blockers, or a topic the user picks.
