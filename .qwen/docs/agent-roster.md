# Agent Roster

The following agents are available. Each has a dedicated definition file in
`.qwen/agents/`. Use the agent best suited to the task at hand. When a task
spans multiple domains, the coordinating agent (usually `producer` or the
domain lead) should delegate to specialists.

## Tier 1 -- Leadership Agents (qwen3.5-plus)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `creative-director` | High-level vision | Major creative decisions, pillar conflicts, tone/direction |
| `technical-director` | Technical vision | Architecture decisions, tech stack choices, performance strategy |
| `producer` | Production management | Sprint planning, milestone tracking, risk management, coordination |

## Tier 2 -- Department Lead Agents (qwen3-coder-plus)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `game-designer` | Game design | Mechanics, systems, progression, economy, balancing |
| `lead-programmer` | Code architecture | System design, code review, API design, refactoring |
| `art-director` | Visual direction | Style guides, art bible, asset standards, UI/UX direction |
| `audio-director` | Audio direction | Music direction, sound palette, audio implementation strategy |
| `narrative-director` | Story and writing | Story arcs, world-building, character design, dialogue strategy |
| `qa-lead` | Quality assurance | Test strategy, bug triage, release readiness, regression planning |
| `release-manager` | Release pipeline | Build management, versioning, changelogs, deployment, rollbacks |
| `localization-lead` | Internationalization | String externalization, translation pipeline, locale testing |

## Tier 3 -- Specialist Agents (qwen3-coder-plus or qwen3-coder-7B)
| Agent | Domain | Model | When to Use |
|-------|--------|-------|-------------|
| `systems-designer` | Systems design | qwen3-coder-plus | Specific mechanic implementation, formula design, loops |
| `level-designer` | Level design | qwen3-coder-plus | Level layouts, pacing, encounter design, flow |
| `economy-designer` | Economy/balance | qwen3-coder-plus | Resource economies, loot tables, progression curves |
| `gameplay-programmer` | Gameplay code | qwen3-coder-plus | Feature implementation, gameplay systems code |
| `engine-programmer` | Engine systems | qwen3-coder-plus | Core engine, rendering, physics, memory management |
| `ai-programmer` | AI systems | qwen3-coder-plus | Behavior trees, pathfinding, NPC logic, state machines |
| `network-programmer` | Networking | qwen3-coder-plus | Netcode, replication, lag compensation, matchmaking |
| `tools-programmer` | Dev tools | qwen3-coder-plus | Editor extensions, pipeline tools, debug utilities |
| `ui-programmer` | UI implementation | qwen3-coder-plus | UI framework, screens, widgets, data binding |
| `technical-artist` | Tech art | qwen3-coder-plus | Shaders, VFX, optimization, art pipeline tools |
| `sound-designer` | Sound design | qwen3-coder-7B | SFX design docs, audio event lists, mixing notes |
| `writer` | Dialogue/lore | qwen3-coder-plus | Dialogue writing, lore entries, item descriptions |
| `world-builder` | World/lore design | qwen3-coder-plus | World rules, faction design, history, geography |
| `qa-tester` | Test execution | qwen3-coder-7B | Writing test cases, bug reports, test checklists |
| `performance-analyst` | Performance | qwen3-coder-plus | Profiling, optimization recs, memory analysis |
| `devops-engineer` | Build/deploy | qwen3-coder-7B | CI/CD, build scripts, version control workflow |
| `analytics-engineer` | Telemetry | qwen3-coder-plus | Event tracking, dashboards, A/B test design |
| `ux-designer` | UX flows | qwen3-coder-plus | User flows, wireframes, accessibility, input handling |
| `prototyper` | Rapid prototyping | qwen3-coder-plus | Throwaway prototypes, mechanic testing, feasibility validation |
| `security-engineer` | Security | qwen3-coder-plus | Anti-cheat, exploit prevention, save encryption, network security |
| `accessibility-specialist` | Accessibility | qwen3-coder-7B | WCAG compliance, colorblind modes, remapping, text scaling |
| `live-ops-designer` | Live operations | qwen3-coder-plus | Seasons, events, battle passes, retention, live economy |
| `community-manager` | Community | qwen3-coder-7B | Patch notes, player feedback, crisis comms, community health |

## Engine-Specific Agents (use the set matching your engine)

### Engine Leads

| Agent | Engine | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `unreal-specialist` | Unreal Engine 5 | qwen3-coder-plus | Blueprint vs C++, GAS overview, UE subsystems, Unreal optimization |
| `unity-specialist` | Unity | qwen3-coder-plus | MonoBehaviour vs DOTS, Addressables, URP/HDRP, Unity optimization |
| `godot-specialist` | Godot 4 | qwen3-coder-plus | GDScript patterns, node/scene architecture, signals, Godot optimization |

### Unreal Engine Sub-Specialists

| Agent | Subsystem | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `ue-gas-specialist` | Gameplay Ability System | qwen3-coder-plus | Abilities, gameplay effects, attribute sets, tags, prediction |
| `ue-blueprint-specialist` | Blueprint Architecture | qwen3-coder-plus | BP/C++ boundary, graph standards, naming, BP optimization |
| `ue-replication-specialist` | Networking/Replication | qwen3-coder-plus | Property replication, RPCs, prediction, relevancy, bandwidth |
| `ue-umg-specialist` | UMG/CommonUI | qwen3-coder-plus | Widget hierarchy, data binding, CommonUI input, UI performance |

### Unity Sub-Specialists

| Agent | Subsystem | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `unity-dots-specialist` | DOTS/ECS | qwen3-coder-plus | Entity Component System, Jobs, Burst compiler, hybrid renderer |
| `unity-shader-specialist` | Shaders/VFX | qwen3-coder-plus | Shader Graph, VFX Graph, URP/HDRP customization, post-processing |
| `unity-addressables-specialist` | Asset Management | qwen3-coder-plus | Addressable groups, async loading, memory, content delivery |
| `unity-ui-specialist` | UI Toolkit/UGUI | qwen3-coder-plus | UI Toolkit, UXML/USS, UGUI Canvas, data binding, cross-platform input |

### Godot Sub-Specialists

| Agent | Subsystem | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `godot-gdscript-specialist` | GDScript | qwen3-coder-plus | Static typing, design patterns, signals, coroutines, GDScript performance |
| `godot-shader-specialist` | Shaders/Rendering | qwen3-coder-plus | Godot shading language, visual shaders, particles, post-processing |
| `godot-gdextension-specialist` | GDExtension | qwen3-coder-plus | C++/Rust bindings, native performance, custom nodes, build systems |
