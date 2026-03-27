# Qwen Code Game Studios

Turn [Qwen Code](https://github.com/QwenLM/qwen-code) into a full game dev studio — 48 AI agents, 37 workflow skills, and a complete coordination system mirroring real studio hierarchy. Optimized for the Qwen3 model family.

> Adapted from [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) for the Qwen3-Coder ecosystem.

## Why This Exists

Building a game solo with AI is powerful — but a single chat session has no structure. No one stops you from hardcoding magic numbers, skipping design docs, or writing spaghetti code. There's no QA pass, no design review, no one asking "does this actually fit the game's vision?"

Qwen Code Game Studios solves this by giving your AI session the structure of a real studio. Instead of one general-purpose assistant, you get 48 specialized agents organized into a studio hierarchy — directors who guard the vision, department leads who own their domains, and specialists who do the hands-on work. Each agent has defined responsibilities, escalation paths, and quality gates.

The result: you still make every decision, but now you have a team that asks the right questions, catches mistakes early, and keeps your project organized from first brainstorm to launch.

## Table of Contents

- [What's Included](#whats-included)
- [Studio Hierarchy](#studio-hierarchy)
- [Slash Commands](#slash-commands)
- [Getting Started](#getting-started)
- [Upgrading](#upgrading)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Design Philosophy](#design-philosophy)
- [Customization](#customization)
- [Platform Support](#platform-support)
- [License](#license)

## What's Included

```
/start
```
```
/sprint-plan
```
```
/code-review
```
```
/brainstorm
```

## Studio Hierarchy

Agents are organized into three tiers, matching how real studios operate:

```
Tier 1 — Directors (qwen3.5-plus, enable_thinking: true)
  creative-director
  technical-director
  producer

Tier 2 — Department Leads (qwen3-coder-plus, enable_thinking: true)
  game-designer
  lead-programmer
  art-director
  audio-director
  narrative-director
  qa-lead
  release-manager
  localization-lead

Tier 3 — Specialists (qwen3-coder-plus / qwen3-coder-7B)
  gameplay-programmer    engine-programmer     ai-programmer
  network-programmer     tools-programmer      ui-programmer
  systems-designer       level-designer        economy-designer
  technical-artist       sound-designer        writer
  world-builder          ux-designer           prototyper
  performance-analyst    devops-engineer       analytics-engineer
  security-engineer      qa-tester             accessibility-specialist
  live-ops-designer      community-manager
```

### Qwen3 Model Mapping

| Tier | Original (Claude) | Qwen3 Equivalent |
|------|-------------------|-------------------|
| 1 — Directors | Opus | `qwen3.5-plus` |
| 2 — Leads | Sonnet | `qwen3-coder-plus` |
| 3 — Specialists | Sonnet/Haiku | `qwen3-coder-plus` / `qwen3-coder-7B` |

All Tier 1 and Tier 2 agents use `enable_thinking: true` for structured reasoning via `<thinking>` tags.

### Engine Specialists

The template includes agent sets for all three major engines. Use the set that matches your project:

```
godot-specialist
```
```
unity-specialist
```
```
unreal-specialist
```

## Slash Commands

Type `/` in Qwen Code to access all 37 skills:

**Reviews & Analysis**
`/design-review` `/code-review` `/balance-check` `/asset-audit` `/scope-check` `/perf-profile` `/tech-debt`

**Production**
`/sprint-plan` `/milestone-review` `/estimate` `/retrospective` `/bug-report`

**Project Management**
`/start` `/project-stage-detect` `/reverse-document` `/gate-check` `/map-systems` `/design-system`

**Release**
`/release-checklist` `/launch-checklist` `/changelog` `/patch-notes` `/hotfix`

**Creative**
`/brainstorm` `/playtest-report` `/prototype` `/onboard` `/localize`

**Team Orchestration** (coordinate multiple agents on a single feature)
`/team-combat` `/team-narrative` `/team-ui` `/team-release` `/team-polish` `/team-audio` `/team-level`

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Qwen Code](https://github.com/QwenLM/qwen-code) (`npm install -g @qwen-code/qwen-code`)
- Recommended: [jq](https://jqlang.github.io/jq/) (for hook validation) and Python 3 (for JSON validation)

All hooks fail gracefully if optional tools are missing — nothing breaks, you just lose validation.

### Setup

1. **Clone or use as template:**
   ```bash
   git clone https://github.com/feyurdakul/Qwen-Code-Game-Studios.git my-game
   cd my-game
   ```

2. **Configure your API credentials** (choose one):

   **Option A — Qwen OAuth (Recommended):**
   ```bash
   qwen
   # Follow browser authentication
   ```

   **Option B — API Key (Alibaba Cloud ModelStudio):**
   ```bash
   export OPENAI_API_KEY="your_api_key_here"
   export OPENAI_BASE_URL="https://dashscope-intl.aliyuncs.com/compatible-mode/v1"
   export OPENAI_MODEL="qwen3-coder-plus"
   ```

   **Option C — OpenRouter (Free Tier):**
   ```bash
   export OPENAI_API_KEY="your_api_key_here"
   export OPENAI_BASE_URL="https://openrouter.ai/api/v1"
   export OPENAI_MODEL="qwen/qwen3-coder:free"
   ```

3. **Open Qwen Code and start a session:**
   ```bash
   qwen
   ```

4. **Run `/start`** — the system asks where you are (no idea, vague concept, clear design, existing work) and guides you to the right workflow. No assumptions.

   Or jump directly to a specific skill:
   - `/brainstorm` — explore game ideas from scratch
   - `/setup-engine godot 4.6` — configure your engine
   - `/project-stage-detect` — analyze an existing project

### YOLO Mode

For automated studio operations without confirmation prompts:

```bash
qwen --yolo
```

## Upgrading

Already using an older version? See [UPGRADING.md](UPGRADING.md) for step-by-step migration instructions.

## Project Structure

```
QWEN.md                         # Master configuration
.qwen/
  settings.json                 # Hooks, permissions, safety rules
  agents/                       # 48 agent definitions (markdown + YAML frontmatter)
  skills/                       # 37 slash commands (subdirectory per skill)
  hooks/                        # 8 hook scripts (bash, cross-platform)
  rules/                        # 11 path-scoped coding standards
  docs/                         # Usage guides, agent roster, templates
    templates/                  # 29 document templates
src/                            # Game source code
assets/                         # Art, audio, VFX, shaders, data files
design/                         # GDDs, narrative docs, level designs
docs/                           # Technical documentation and ADRs
tests/                          # Test suites
tools/                          # Build and pipeline tools
prototypes/                     # Throwaway prototypes (isolated from src/)
production/                     # Sprint plans, milestones, release tracking
```

## How It Works

### Agent Coordination

Agents follow a structured delegation model:

1. **Vertical delegation** — directors delegate to leads, leads delegate to specialists
2. **Horizontal consultation** — same-tier agents can consult each other but can't make binding cross-domain decisions
3. **Conflict resolution** — disagreements escalate up to the shared parent (creative-director for design, technical-director for technical)
4. **Change propagation** — cross-department changes are coordinated by producer
5. **Domain boundaries** — agents don't modify files outside their domain without explicit delegation

### Collaborative, Not Autonomous

This is not an auto-pilot system. Every agent follows a strict collaboration protocol:

1. **Ask** — agents ask questions before proposing solutions
2. **Present options** — agents show 2-4 options with pros/cons
3. **You decide** — the user always makes the call
4. **Draft** — agents show work before finalizing
5. **Approve** — nothing gets written without your sign-off

You stay in control. The agents provide structure and expertise, not autonomy.

### Automated Safety

Hooks run automatically on every session:

| Hook | Trigger |
|------|---------|
| `session-start.sh` | Session begins |
| `detect-gaps.sh` | After `/start` |
| `validate-commit.sh` | Before `git commit` |
| `validate-push.sh` | Before `git push` |
| `validate-assets.sh` | After writing to `assets/` |
| `pre-compact.sh` | Before context compaction |
| `session-stop.sh` | Session ends |
| `log-agent.sh` | Subagent starts |

Permission rules in `settings.json` auto-allow safe operations (git status, test runs) and block dangerous ones (force push, `rm -rf`, reading `.env` files).

### Path-Scoped Rules

Coding standards are automatically enforced based on file location:

| Path | Standards |
|------|-----------|
| `src/gameplay/**` | Gameplay coding standards |
| `src/core/**` | Engine/core coding standards |
| `src/ai/**` | AI systems standards |
| `src/networking/**` | Network code standards |
| `src/ui/**` | UI code standards |
| `design/gdd/**` | Design document standards |
| `tests/**` | Test writing standards |
| `prototypes/**` | Prototype rules (relaxed) |

## Design Philosophy

This template is grounded in professional game development practices:

- **MDA Framework** — Mechanics, Dynamics, Aesthetics analysis for game design
- **Self-Determination Theory** — Autonomy, Competence, Relatedness for player motivation
- **Flow State Design** — Challenge-skill balance for player engagement
- **Bartle Player Types** — Audience targeting and validation
- **Verification-Driven Development** — Tests first, then implementation

## Customization

This is a template, not a locked framework. Everything is meant to be customized:

- **Add/remove agents** — delete agent files you don't need, add new ones for your domains
- **Edit agent prompts** — tune agent behavior, add project-specific knowledge
- **Modify skills** — adjust workflows to match your team's process
- **Add rules** — create new path-scoped rules for your project's directory structure
- **Tune hooks** — adjust validation strictness, add new checks
- **Pick your engine** — use the Godot, Unity, or Unreal agent set (or none)

## Platform Support

Tested on macOS and Linux. All hooks use POSIX-compatible patterns (`grep -E`, not `grep -P`) and include fallbacks for missing tools. Works on Windows with Git Bash.

## License

MIT License. See [LICENSE](LICENSE) for details.
