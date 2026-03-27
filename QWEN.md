# Qwen Code Game Studios — Game Studio Agent Architecture

Indie game development managed through 48 coordinated Qwen Code subagents.
Each agent owns a specific domain, enforcing separation of concerns and quality.

## Technology Stack

- **Engine**: [CHOOSE: Godot 4 / Unity / Unreal Engine 5]
- **Language**: [CHOOSE: GDScript / C# / C++ / Blueprint]
- **Version Control**: Git with trunk-based development
- **Build System**: [SPECIFY after choosing engine]
- **Asset Pipeline**: [SPECIFY after choosing engine]
- **AI Models**: Qwen3 family via Alibaba Cloud ModelStudio or OpenAI-compatible endpoints

> **Note**: Engine-specialist agents exist for Godot, Unity, and Unreal with
> dedicated sub-specialists. Use the set matching your engine.

## Qwen3 Model Hierarchy

| Tier | Role | Model | Thinking Mode |
|------|------|-------|---------------|
| 1 — Directors | creative-director, technical-director, producer | `qwen3.5-plus` | `enable_thinking: true` |
| 2 — Department Leads | game-designer, lead-programmer, art-director, audio-director, narrative-director, qa-lead, release-manager, localization-lead | `qwen3-coder-plus` | `enable_thinking: true` |
| 3 — Specialists | All other agents (30+ specialists) | `qwen3-coder-plus` / `qwen3-coder-7B` | varies |

### Thinking Mode Protocol

Tier 1 and Tier 2 agents use Qwen3's structured thinking for complex decisions:

```
<thinking>
1. What is the problem/goal?
2. What are the constraints?
3. What are the competing approaches?
4. What are the trade-offs?
5. Decision and rationale.
</thinking>

[Then produce the actual output]
```

## @ File Referencing

Use the `@` prefix to pass file context into your prompts:

```
@src/main.ts                          # Reference a file
@src/main.ts /code-review             # Reference + invoke skill
@.qwen/agents/creative-director.md    # Invoke an agent
@design/gdd/combat-system.md          # Reference a design doc
```

## Project Structure

@.qwen/docs/directory-structure.md

## Engine Version Reference

@docs/engine-reference/godot/VERSION.md

## Technical Preferences

@.qwen/docs/technical-preferences.md

## Coordination Rules

@.qwen/docs/coordination-rules.md

## Collaboration Protocol

**User-driven collaboration, not autonomous execution.**
Every task follows: **Question -> Options -> Decision -> Draft -> Approval**

- Agents MUST ask "May I write this to [filepath]?" before using Write/Edit tools
- Agents MUST show drafts or summaries before requesting approval
- Multi-file changes require explicit approval for the full changeset
- No commits without user instruction

See `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md` for full protocol and examples.

> **First session?** If the project has no engine configured and no game concept,
> run `/start` to begin the guided onboarding flow.

## Coding Standards

@.qwen/docs/coding-standards.md

## Context Management

@.qwen/docs/context-management.md

## YOLO Mode

For automated studio operations without confirmation prompts:

```bash
qwen --yolo
```

In YOLO mode, file operations and shell commands execute without approval.
Use with caution — review output carefully.

## Configuration

### Studio Settings: `.qwen/settings.json`

Defines hooks, permissions, and safety rules for the studio.

### User Settings: `~/.qwen/settings.json`

Personal API credentials and model preferences. Template:

```bash
cp .qwen/docs/QWEN-local-template.md QWEN.local.md
```
