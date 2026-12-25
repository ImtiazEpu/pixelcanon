# User avatars

- Applies to: avatars, member lists, comments, assignees, presence indicators, avatar stacks

## Rules

Problem: with no photo, every user shows as the same grey silhouette, so nobody is recognizable.

1. **Fallback:** no photo means two initials on a color picked by hashing the name. The palette is 8 fixed colors. The same person gets the same color everywhere (comments, tasks and so on).
2. **Shape:** circles for people, rounded squares for teams.
3. **Stacks:** overlap about 30%, with a 2px ring around each avatar. After four faces, show `+N`.
4. **Status dot:** 25% of the avatar's diameter, bottom right, with the same 2px ring.
5. **Sizes:** only 24, 32, 40 and 64px. Initials are 40% of the diameter.

Mistakes to avoid:
- Grey silhouette placeholders
- The same shape for people and teams
- Stacks with no overlap and no ring
- A tiny status dot with no ring
- Arbitrary sizes such as 22, 29, 37, 41, 58px

## Calculated sizes

| Avatar | Initials (40%) | Status dot (25%) | Stack overlap (~30%) |
|---|---|---|---|
| 24px | 9.6px | 6px | 7px |
| 32px | 12.8px | 8px | 10px |
| 40px | 16px | 10px | 12px |
| 64px | 25.6px | 16px | 19px |

## Implementation notes

- Hash a stable user ID instead of the name if names can change or repeat; otherwise a rename changes the color.
- The ring should match the surface behind the avatar, including in dark mode and on hovered rows.
- Check that initials have at least 4.5:1 contrast on all 8 colors.
- At 24px the initials are under 10px. Consider one letter there, and make the full name available.
- Handle one-word names, non-Latin names, emoji and empty names.
- If a photo fails to load, fall back to initials too.
- Do not rely on the dot's color alone for status; add accessible text.
- Give the avatar an accessible name, or hide it from screen readers when the name is already beside it.

## Checklist

- [ ] No grey silhouettes for named users
- [ ] Same user, same color on every screen
- [ ] People are circles, teams are rounded squares
- [ ] Stacks: ~30% overlap, 2px ring, `+N` after four
- [ ] Status dot: 25%, bottom right, 2px ring
- [ ] Only 24, 32, 40 and 64px in use
