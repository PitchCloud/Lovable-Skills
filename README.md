# Lovable-Skills

PitchCloud custom skills for Claude Code.

## Structure

```
skills/
  <skill-name>/
    SKILL.md        # skill content and metadata
```

## Adding a skill

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with frontmatter:

```markdown
---
name: your-skill-name
description: One-line trigger description shown in the skill list
---

# Skill Title

Your skill content here.
```

3. Commit and push — Claude picks up changes on next plugin update.

## Installation

This repo is registered as a marketplace. To install:

```
/plugins install lovable-skills@pitchcloud-marketplace
```
