# User avatars

- Applies to: avatars, member lists, comments, assignees, presence indicators, avatar stacks

## Rules

Problem: with no photo, every user shows as the same grey silhouette, so nobody is recognizable.

1. **Fallback:** no photo means two initials on a color picked by hashing the name. The palette is 8 fixed colors. The same person gets the same color everywhere (comments, tasks and so on).
2. **Shape:** circles for people, rounded squares for teams.
3. **Stacks:** overlap about 30%, with a 2px ring around each avatar. After four faces, show `+N`.
4. **Status dot:** 25% of the avatar's diameter, bottom right, with the same 2px ring.
5. **Sizes:** only 24, 32, 40 and 64px. Most products need three: 24px in lists, 32px in headers and 40px in profiles. Initials are 40% of the diameter.
6. **Fall back in order:** photo, then initials, then a generic person icon when there's no name. Never show a broken image.
7. **Two letters, or one when tiny:** two letters read as a person. Below 24px, use one.
8. **One status signal:** a dot or a colored ring around the avatar. Never both, and no extra badges on top.

Mistakes to avoid:
- Grey silhouette placeholders
- The same shape for people and teams
- Stacks with no overlap and no ring
- A tiny status dot with no ring
- A broken image when a photo fails to load
- A dot, a label and a warning on the same avatar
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
- At 24px the initials are under 10px, so check that two letters are readable in your font. Make the full name available.
- If status is a ring, leave a gap between it and the avatar, and don't use rings for anything else, such as selection.
- Handle one-word names, non-Latin names, emoji and empty names.
- If a photo fails to load, fall back to initials too.
- Do not rely on the dot's color alone for status; add accessible text.
- Give the avatar an accessible name, or hide it from screen readers when the name is already beside it.

## Checklist

- [ ] No grey silhouettes for named users, and no broken images
- [ ] One status signal per avatar
- [ ] Same user, same color on every screen
- [ ] People are circles, teams are rounded squares
- [ ] Stacks: ~30% overlap, 2px ring, `+N` after four
- [ ] Status dot: 25%, bottom right, 2px ring
- [ ] Only 24, 32, 40 and 64px in use
