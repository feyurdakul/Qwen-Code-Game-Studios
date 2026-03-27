# QWEN.local.md Template

Copy this file to the project root as `QWEN.local.md` for personal overrides.
This file is gitignored and will not be committed.

```markdown
# Personal Preferences

## Model Preferences
- Prefer qwen3.5-plus for complex design tasks
- Use qwen3-coder-7B for quick lookups and simple edits

## Workflow Preferences
- Always run tests after code changes
- Compact context proactively at 60% usage
- Use /clear between unrelated tasks

## Local Environment
- Python command: python (or py / python3)
- Shell: Git Bash on Windows
- IDE: VS Code with Qwen Code extension

## Communication Style
- Keep responses concise
- Show file paths in all code references
- Explain architectural decisions briefly

## Personal Shortcuts
- When I say "review", run /code-review on the last changed files
- When I say "status", show git status + sprint progress
```

## Setup

1. Copy this template to your project root: `cp .qwen/docs/QWEN-local-template.md QWEN.local.md`
2. Edit to match your preferences
3. Verify `QWEN.local.md` is in `.gitignore` (Qwen Code reads it from the project root)
