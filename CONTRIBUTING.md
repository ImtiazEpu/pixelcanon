# Contributing

Thanks for helping improve PixelCanon. This guide covers what we accept and how to submit it.

## Ways to contribute

- **Add a topic** that isn't covered yet.
- **Improve a topic** with a missing rule, a clearer value or a useful edge case.
- **Correct a mistake**, such as a wrong value, outdated research or a broken link.
- **Improve a topic** with a missing case or a clearer example.
- **Improve a workflow** in `skills/pixelcanon/workflows/`. The folders `skills/audit`, `design`, `review` and `restyle` only start these, so keep the steps in the workflow files.

For a new topic or a change to an existing rule, open an issue first so we can agree on the scope. Small fixes can go straight to a pull request.

## What makes a good rule

A rule must be:

1. **Specific.** Give a value, range or clear condition. "Use 24px between groups", not "use enough space".
2. **Checkable.** Someone can look at a screen or the code and say whether it passes.
3. **Supported.** Explain in the pull request why the rule works, with a link to evidence such as research, a standard or an established design system.
4. **General.** It works across frameworks and brands. Don't include rules for one product's style.
5. **Accessible.** It doesn't conflict with [WCAG 2.2](https://www.w3.org/TR/WCAG22/) level AA.

We don't accept personal taste without a reason, promotional links, or framework tutorials.

## Content rules

- **Write in your own words.** Don't paste captions, article text, screenshots or video frames.
- **Only submit what you have the right to share.** Your contribution is released under the [MIT License](LICENSE).
- **Check research claims.** If you quote a study or a statistic, link to it under "Research check" and note newer findings.
- **Keep the parts separate.** Core rules go under "Rules". Accessibility, responsive and edge-case advice goes under "Implementation notes".

AI-assisted contributions are fine, but you are responsible for checking every value and claim.

## Add a topic

1. Fork the repository and create a branch:

   ```bash
   git checkout -b topic/<topic-name>
   ```

2. Copy the template:

   ```bash
   cp docs/topic-template.md skills/pixelcanon/references/<topic-name>.md
   ```

   Use lowercase words joined by hyphens, such as `empty-states.md`.

3. Fill in every section. Delete the optional ones you don't need.
4. In `skills/pixelcanon/SKILL.md`, add a row to the Topics table. If the current `description` doesn't cover your topic, extend it and keep it short.
5. In `README.md`, add a row to the Topics table.
6. In `CHANGELOG.md`, add a line under "Unreleased".

## Writing style

- Use plain English and short sentences.
- Start each rule with a bold label: `**Duration:** 4 seconds plus 1 second per 10 words.`
- Write units without a space: `24px`, `4s`, `30%`.
- Prefer 5 to 7 rules per topic. Split the topic if it needs many more.
- Keep each topic file under about 80 lines, because Claude reads the whole file.
- If your rule conflicts with one in another topic, say so in the pull request and link the two files.

## Test your change

1. Check the plugin files from the repository root:

   ```bash
   claude plugin validate .
   ```

2. Open Claude Code with your branch loaded, from a project with UI:

   ```bash
   claude --plugin-dir /path/to/your/pixelcanon
   ```

3. Ask for something your topic covers, without naming the skill. Check that Claude reads your file.
4. Ask for a review of a screen that breaks one of your rules. Check that Claude finds it.

Describe what you tried in the pull request.

## Commits and branches

| Change | Branch | Commit message |
|---|---|---|
| New topic | `topic/<name>` | `Add empty states topic` |
| Fix | `fix/<name>` | `Fix toast duration value` |
| Documentation | `docs/<name>` | `Clarify install steps` |

Write commit messages in the imperative, and keep each pull request to one topic or fix.

## Review

A maintainer checks the reasoning, the values, accessibility and overlap with other topics. You may be asked for changes. A new rule needs a clear reason before it can be merged.

## Releases (maintainers)

New topics collect under "Unreleased" in the changelog, and go out together in one release for about every five topics. Fixes can be released sooner. Plugin users only receive an update when the version changes. For each release:

1. Raise `version` in `.claude-plugin/plugin.json`.
2. Move the "Unreleased" lines in `CHANGELOG.md` under the same version and date.

## Questions

Open an [issue](https://github.com/imtiazepu/pixelcanon/issues). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
