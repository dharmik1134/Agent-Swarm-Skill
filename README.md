# AI Swarm

**More verified work. Less wasted reasoning.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) ![Claude Code](https://img.shields.io/badge/Claude_Code-supported-8A2BE2) ![Codex](https://img.shields.io/badge/Codex-supported-444444) ![Antigravity](https://img.shields.io/badge/Antigravity-profile-4285F4)

AI Swarm is an open-source, cross-IDE **instruction skill for coding agents**. It encourages parallel delegation where supported, assigns reasoning effort proportionate to the work, avoids redundant context and filler, and applies four Karpathy-inspired engineering principles to produce leaner, verified code.

It is **not** a standalone runtime and cannot enable subagents, model access or quota changes that your IDE does not provide.

## Why use it?
- **Multi-agent organization:** Queen orchestrates, Scouts discover, Workers implement, Guardians verify, Repairers fix.
- **Adaptive reasoning:** Low for mechanical work, medium for implementation, high for consequential analysis.
- **Token/quota economy:** Narrow agent contexts, no needless agents, no repeated repo dumps.
- **Engineering discipline:** Think before coding, simplicity first, surgical changes, goal-driven execution.
- **No BS:** Start promptly, communicate material assumptions and blockers, deliver artifacts and actual test results.

## Architecture

```mermaid
flowchart TD
    Q[Queen / Orchestrator] --> S[Scout / Discovery]
    Q --> A[Architect / Optional]
    Q --> W1[Worker A]
    Q --> W2[Worker B]
    S --> W1
    S --> W2
    A --> W1
    A --> W2
    W1 --> G[Guardian / Verification]
    W2 --> G
    G -->|Defect| R[Repairer]
    R --> G
    G -->|Verified| D[Deliver and stop]
```

## Installation

Clone:

```bash
git clone https://github.com/dharmik1134/Agent-Swarm-Skill.git
cd Agent-Swarm-Skill
```

Choose **one** of these packages, and run its command from the cloned repo. Replace `/path/to/project` with your project path.

### Claude Code
```bash
mkdir -p /path/to/project/.claude/skills
cp -R claude-code/ai-swarm /path/to/project/.claude/skills/
```

### OpenAI Codex
```bash
mkdir -p /path/to/project/.agents/skills
cp -R codex/ai-swarm /path/to/project/.agents/skills/
```

### Google Antigravity
```bash
mkdir -p /path/to/project/.agent/skills
cp -R antigravity/ai-swarm /path/to/project/.agent/skills/
```

**Windows:** Use File Explorer to copy the corresponding `ai-swarm` directory into the shown hidden folder inside your project. Your IDE may require a restart/reload. Confirm skill discovery rules and supported paths for your installed IDE version, especially Antigravity.

## Usage

Ask your coding agent:

> Use the ai-swarm skill to fix the failing authentication tests. Investigate independent causes in parallel where tools support it, make only necessary code changes, run relevant checks, and return the fix and actual verification.

Or:

> Use AI Swarm under a limited quota to implement this feature. Keep Scout work low-effort, Workers medium-effort, and reserve deep Guardian reasoning for critical issues.

## Reasoning budget

| Role | Typical effort | Function |
|---|---|---|
| Queen | Medium | Scope, delegation, integration |
| Scout | Low | Relevant file and API discovery |
| Architect (optional) | Medium / High | Complex design decisions |
| Worker | Medium | Implementation |
| Guardian | Low for tools; High for risk | Testing and review |
| Repairer (on demand) | Low / Medium | Targeted fixes |

Levels are guidance, **not universal UI controls or billing guarantees**. Some hosts cannot set per-agent reasoning effort or run parallel agents. In that case the skill conserves tokens through focused context and fewer unnecessary operations.

## Karpathy-inspired principles

1. **Think Before Coding:** Surface consequential assumptions and tradeoffs; inspect before changing.
2. **Simplicity First:** No speculative features, needless abstractions or unnecessary complexity.
3. **Surgical Changes:** Only modify what the task requires; preserve unrelated code and comments.
4. **Goal-Driven Execution:** Establish verifiable outcomes, use tests and verify real results.

Inspired by [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) and [Karpathy-inspired Claude Code guidelines](https://github.com/multica-ai/andrej-karpathy-skills). This is an independent project, not affiliated with or endorsed by Andrej Karpathy, Anthropic, OpenAI or Google.

## Repository layout

```text
Agent-Swarm-Skill/
├── README.md
├── LICENSE
├── .gitignore
├── claude-code/
│   ├── README.md
│   └── ai-swarm/SKILL.md
├── codex/
│   ├── README.md
│   └── ai-swarm/SKILL.md
└── antigravity/
    ├── README.md
    └── ai-swarm/SKILL.md
```

## Contributing

Open an issue or PR with the IDE and version, reproduction steps, expected/actual behavior, and whether native subagents and effort controls are available. Keep platform-specific changes in their own package.

## License

[MIT](LICENSE) — Copyright © 2026 dharmik1134.
