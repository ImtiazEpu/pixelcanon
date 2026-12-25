---
name: audit
description: Find and rank design problems in existing UI, without changing files.
argument-hint: "[path, page or component]"
disable-model-invocation: true
---

# PixelCanon audit

Target: $ARGUMENTS

1. Read `${CLAUDE_PLUGIN_ROOT}/skills/pixelcanon/SKILL.md` for the rules, topics and order of priority.
2. Follow `${CLAUDE_PLUGIN_ROOT}/skills/pixelcanon/workflows/audit.md` step by step.

Topic files are in `${CLAUDE_PLUGIN_ROOT}/skills/pixelcanon/references/`. If no target is given, use the default that the workflow describes.
