---
name: review
description: Check the UI changes on this branch or pull request before merging, without changing files.
argument-hint: "[branch, commit or pull request]"
disable-model-invocation: true
---

# PixelCanon review

Target: $ARGUMENTS

1. Read `${CLAUDE_PLUGIN_ROOT}/skills/pixelcanon/SKILL.md` for the rules, topics and order of priority.
2. Follow `${CLAUDE_PLUGIN_ROOT}/skills/pixelcanon/workflows/review.md` step by step.

Topic files are in `${CLAUDE_PLUGIN_ROOT}/skills/pixelcanon/references/`. If no target is given, use the default that the workflow describes.
