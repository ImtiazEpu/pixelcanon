# Design

Plan a new screen or component, agree on it, then build it.

## Steps

1. **Read before asking.** Check the README, `DESIGN.md`, `CLAUDE.md`, tokens, shared components and a similar existing screen. Reuse what you find.
2. **Fill the gaps.** You need to know who uses the screen, the one thing they come to do, what data it shows, and what can go wrong. Ask only what the project doesn't answer: three questions at most, in one message. For a small or clear request, state your assumptions and continue.
3. **Rank the content.** Name one main action, then secondary actions, then everything else. If two actions seem equally important, choose one and say why.
4. **Write a short plan** and show it to the user:
   - Purpose, in one sentence
   - Main action and secondary actions
   - Layout, as a small text sketch for phone and desktop
   - States: loading, empty, error, success, and any others that apply
   - Tokens and components you will reuse, and anything new
5. **Get agreement** for a new screen or a large change. For a small component, continue without waiting.
6. **Build it.** Read the matching topic files first. Include every state in the plan, not only the one with perfect data. Follow the project's framework and file structure.
7. **Check your work** against the checklists you used, at a phone width, in dark mode if the product has it, and with only the keyboard. Fix what fails.

## Finish

Say what you built, which assumptions you made, and what still needs real data or a decision. Keep it short.

If the project has no design system, use its existing colors and fonts, and offer to write a `DESIGN.md`. If it has no tokens either, offer the starter set in `design-tokens.md`. Don't create either unless the user agrees.
