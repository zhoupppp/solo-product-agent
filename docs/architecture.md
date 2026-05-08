# System Architecture

Solo Product Agent is a Claude Code plugin with 7+1 skill-based agents organized around a Decision Gate model.

## Core Concepts

### Decision Gates
Four checkpoints where the user makes a real decision. The AI works autonomously between gates.

```
Gate 0 → Gate 1 → Gate 2 → Gate 3
```

See [decision-gates.md](decision-gates.md) for full details.

### Skill-Based Agents
Each agent is a Claude Code skill (`SKILL.md`) with a specific role, anti-drift rules, and output format. Skills are invoked by Claude based on context — the router skill orchestrates which agent to use.

### File System Persistence
Each project maintains state in `.ai-workflow/`:

```
.ai-workflow/
├── state.json          # Current gate, depth, active agent
├── contracts/          # Gate outputs (PMF judgment, PRD, UX contract, etc.)
├── reports/            # Agent outputs
└── iterations/         # Post-launch iteration records
```

This allows session recovery without re-explaining context.

### Adaptive Depth
Three depth levels (Lightweight / Standard / Full) control how thorough each agent is. The router auto-detects based on project signals; users can override.

## Agent Dependency Map

```
solo-router (always first)
    │
    ├── solo-market-validator ──────────────────────────────── Gate 0
    ├── solo-mvp-selector ──────────────────────────────────── Gate 0→1
    │
    ├── solo-product-definer ───────────────────────────────── Gate 1
    ├── solo-scope-guardian ────────────────────────────────── Gate 1
    │
    ├── solo-experience-architect ──────────────────────────── Gate 2
    ├── solo-dev-officer ───────────────────────────────────── Gate 2→3
    │
    └── solo-launch-ops ────────────────────────────────────── Gate 3
```

## Anti-Drift System

Three system-level rules apply to all agents:
- R1: Output must not exceed current gate scope
- R2: All assumptions must be tagged [ASSUMPTION]
- R3: Never skip a gate

Each agent also has domain-specific anti-drift rules in its SKILL.md.
