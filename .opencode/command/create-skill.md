---
name: 'create-skill'
description: "Create a new custom skill for this project — usage: [skill name and purpose]"
---

Use the `skill-creator` skill to create a new reusable skill definition for this project. The new skill will be placed in `.opencode/skills/` with proper frontmatter and structure.

The user may provide arguments as `$ARGUMENTS`. If arguments are provided, use them. Otherwise ask what the new skill should do, when it should be triggered, and what domain it belongs to.
