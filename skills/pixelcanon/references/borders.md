# Borders and dividers

- Applies to: settings pages, cards, lists, tables, inputs

## Rules

Problem: when every group, row and column has a line, the lines compete with the content.

1. **Space between groups:** use a 24px gap instead of an 8px gap with a 1px line.
2. **Background instead of a box:** shift the surface color, such as zinc-900 over zinc-950.
3. **One divider per level:** don't double a row line with a container border.
4. **Faint lines:** keep any remaining lines at 6 to 8% opacity, such as `rgba(255,255,255,0.08)`.
5. **Inset dividers:** start them at the text, not under the icon. For example, 56px for a row with an icon.
6. **Tables:** horizontal lines only. Aligned columns do the rest.
7. **Borders mean state:** save them for focus and selection.

Exception: inputs keep their border, at 3:1 contrast or more. For example, 1.2:1 fails and 3.2:1 passes.

## Implementation notes

- The 0.08 white value is for dark mode. In light mode, use black at a similar opacity.
- Work out the divider inset from the icon size and gap, since 56px only fits one layout.
- Background shifts disappear in forced-colors mode. Add a transparent border that becomes visible there.
- Don't show selection by border color alone; add a check mark or another cue.

## Checklist

- [ ] Groups are separated by space or background, not lines
- [ ] No doubled lines, and no vertical lines in tables
- [ ] Dividers are 6 to 8% opacity and inset to the text
- [ ] Inputs have a border with at least 3:1 contrast
- [ ] Other borders only show focus or selection
