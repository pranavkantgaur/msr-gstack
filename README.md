# msr-gstack

**msr-gstack** turns a general-purpose AI assistant into a team of MSR specialists you can
summon on demand — a multi-agent organization system for companies developing Molten Salt
Reactor (MSR) technology with a focus on thorium energy utilization.

Modeled after the [gstack](https://github.com/garrytan/gstack) multi-agent framework, each
skill gives the AI a specific expert identity and structured workflow.

> **Ready for Claude Code, OpenClaw, OpenAI Codex, and Cursor.**
> Clone and use immediately — no build step, no dependencies.

```bash
git clone https://github.com/pranavkantgaur/msr-gstack
cp -Rf msr-gstack/. .claude/skills/msr-gstack
```

---

## The TMSR Organization

`msr-gstack` models a complete **Thorium Molten Salt Reactor (TMSR) development company**
with three layers — Boss, Decision-Making, and Execution — plus Infrastructure support:

```
┌─────────────────────────────────────────────────────────────────┐
│                        MAIN BOSS                                │
│              /boss  ·  /plan-program-review  ·  /plan-cto-review│
│        Oversees decision-making, execution, and funding         │
└──────────────────────┬──────────────────────────────────────────┘
                       │
          ┌────────────┴───────────┐
          │                        │
          ▼                        ▼
┌─────────────────────┐  ┌─────────────────────────────────────┐
│  DECISION MAKING    │  │           EXECUTION                 │
│  (Expert layer)     │  │        /execute-robot-fleet         │
│                     │  │                                     │
│  /decide-neutronics │  │  Workshop robots for:               │
│  /decide-thermal-   │  │  · Fabrication                      │
│    hydraulics       │  │  · Testing                          │
│  /decide-power-     │  │  · Integration                      │
│    generation       │  │  · Commissioning                    │
│  /review-safety     │  │  · Monitoring                       │
│  /review-salt-      │  │  · Decommissioning                  │
│    chemistry        │  └─────────────────────────────────────┘
│  /review-fuel-cycle │
│  /review-materials  │
│  /review-instrumen- │
│    tation           │
│  /analyse-economics │
└─────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     INFRASTRUCTURE                              │
│  Workshop  ·  Fabrication/Testing/Integration/Control tools    │
│  Data-Store: Literature (external) + Decision & Engineering    │
│              notes (internal, via /retro-rd)                   │
└─────────────────────────────────────────────────────────────────┘
```

### Boss Layer

| Skill | Role | What it does |
|-------|------|--------------|
| `/boss` | Main Boss | Orchestrates expert decisions + robot fleet; manages funding and data-store |
| `/plan-program-review` | Program Director | Strategic milestones, roadmap, phase gating, licensing timelines |
| `/plan-cto-review` | CTO / Chief Scientist | Technical strategy, reactor architecture, R&D prioritization |

### Decision-Making Layer (Expert Specialists)

| Skill | Expert | Domain |
|-------|--------|--------|
| `/decide-neutronics` | Neutronics Expert | k_eff, breeding, reactivity coefficients, shutdown margins |
| `/decide-thermal-hydraulics` | Thermal-Hydraulics Expert | Peak temperatures, freeze margins, natural circulation, decay heat |
| `/decide-power-generation` | Power Generation Expert | Power cycle selection, turbine sizing, grid interface |
| `/review-safety` | Reactor Safety Expert | Defense-in-depth, accident sequences, tritium, licensing |
| `/review-salt-chemistry` | Salt Chemistry Expert | Purification, impurity control, redox, salt handling |
| `/review-fuel-cycle` | Fuel Cycle Chemist | Th-U breeding, Pa-233, pyro-processing, safeguards |
| `/review-materials` | Materials Engineer | Alloy corrosion, irradiation embrittlement, graphite |
| `/review-instrumentation` | I&C Engineer | Sensor selection, safety I&C, tritium measurement, trip logic |
| `/analyse-economics` | Economics & Financing Analyst | LCOE, capital cost, financing structure, construction risk, policy mechanisms, MSR economic advantages |

### Execution Layer

| Skill | Role | What it does |
|-------|------|--------------|
| `/execute-robot-fleet` | Robot Fleet Coordinator | Orchestrates fabrication, testing, integration, commissioning, monitoring, decommissioning |

### Infrastructure Support

| Skill | Role | What it does |
|-------|------|--------------|
| `/retro-rd` | Data-Store / R&D Manager | Captures lessons learned; maintains decision notes and engineering records |

---

## Organizational Model

A TMSR development company has three functional layers and an infrastructure base:

### People

**Decision-Making Experts** advise on all technical choices for the reactor:
- Neutronics expert — core physics, breeding, safety coefficients
- Thermal-hydraulics expert — temperatures, flow, heat removal
- Salt chemistry expert — fluoride salt purification, impurity control
- Power generation expert — heat-to-electricity conversion, grid interface
- Reactor safety expert — defense-in-depth, licensing

**Execution — Robot Fleet** carries out physical work in the workshop:
- Component fabrication, testing, integration
- System commissioning and continuous monitoring
- Decommissioning of retired hardware

**Main Boss** oversees both layers, arbitrates expert disagreements,
and manages funding and program delivery.

### Infrastructure

**Workshop**: Fabrication, testing, integration, commissioning and monitoring labs.
**Tools**: Fabrication, Testing, Integration, Commissioning, Control, Monitoring, Decommissioning.
**Data-Store**:
- *External*: Literature (ORNL archives, academic papers, via `msr_data_layer` MCP)
- *Internal*: Office communications (decision-making notes) + Workshop communications (engineering/execution notes)

### Funding

Resource allocation across decision-making staff, robot fleet operation, workshop
infrastructure, and data-store maintenance — managed by the Main Boss.

---

## How to Use

Each skill is a Markdown file in its own directory. To invoke a skill, point Claude at the
SKILL.md for the role you want:

> Use the role defined in `review-materials/SKILL.md` to review the attached alloy corrosion report.

Or with Claude Code:
> `/review-materials` — analyze the attached corrosion test data for the primary structural alloy.

### Install as Claude Code Skills

```bash
# Add to a project (run from within the cloned msr-gstack directory)
cp -Rf . .claude/skills/msr-gstack
```

Then add to your project's `CLAUDE.md`:
```markdown
## msr-gstack skills
Use these skills for TMSR domain expert reviews:
# Boss layer
- /boss: .claude/skills/msr-gstack/boss/SKILL.md
- /plan-program-review: .claude/skills/msr-gstack/plan-program-review/SKILL.md
- /plan-cto-review: .claude/skills/msr-gstack/plan-cto-review/SKILL.md
# Decision-making experts
- /decide-neutronics: .claude/skills/msr-gstack/decide-neutronics/SKILL.md
- /decide-thermal-hydraulics: .claude/skills/msr-gstack/decide-thermal-hydraulics/SKILL.md
- /decide-power-generation: .claude/skills/msr-gstack/decide-power-generation/SKILL.md
- /review-safety: .claude/skills/msr-gstack/review-safety/SKILL.md
- /review-salt-chemistry: .claude/skills/msr-gstack/review-salt-chemistry/SKILL.md
- /review-fuel-cycle: .claude/skills/msr-gstack/review-fuel-cycle/SKILL.md
- /review-materials: .claude/skills/msr-gstack/review-materials/SKILL.md
- /review-instrumentation: .claude/skills/msr-gstack/review-instrumentation/SKILL.md
- /analyse-economics: .claude/skills/msr-gstack/analyse-economics/SKILL.md
# Execution layer
- /execute-robot-fleet: .claude/skills/msr-gstack/execute-robot-fleet/SKILL.md
# Infrastructure / data-store
- /retro-rd: .claude/skills/msr-gstack/retro-rd/SKILL.md
```

---

## Data Layer Integration

These skills integrate with the
[msr_data_layer](https://github.com/pranavkantgaur/msr_data_layer) MCP server, which provides
RAG-based access to ORNL MSR historical reports, academic papers, and live plant sensor data.
When the MCP server is connected, skills can query the knowledge base for reference data as
part of their review workflows.

---

## Skill Structure

Each SKILL.md follows the gstack pattern:

```yaml
---
name: skill-name
version: 1.0.0
description: |
  One-paragraph description of the expert role and what it reviews.
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - AskUserQuestion
---
```

Followed by:
1. **Role definition** — who the agent is and what it cares about
2. **Structured workflow** — numbered steps to execute
3. **Domain-specific checklists** — MSR-specific review criteria for each area
4. **AskUserQuestion calls** — structured decision points with recommendations
5. **Finding classification** — Critical / Significant / Minor severity levels
6. **Summary output** — findings at a glance

---

## Background

Roles extracted from the SINAP TMSR Pioneer Program (MSR Workshop 2016, Oak Ridge National
Laboratory) — the Chinese Academy of Sciences program to develop the TMSR-LF1 (2 MW liquid-fuel)
and TMSR-SF1 (10 MW solid-fuel) test reactors, covering materials, fuel cycle, reactor
engineering, and supporting technologies.

> **Reference**: Yu, X. and Xu, H. (2016). "Update on SINAP TMSR Research." Presented at
> MSR Workshop 2016, Oak Ridge National Laboratory, October 4–5, 2016.

---

## Agent Readiness

This repository is designed for direct use by AI coding agents.

| Property | Status |
|----------|--------|
| `llms.txt` present | ✅ |
| `.ai/requirements.md` | ✅ |
| `.ai/architecture.md` | ✅ |
| `mcp.json` configured | ✅ |
| `CLAUDE.md` with agent rules | ✅ |
| Zero-dependency install | ✅ (Markdown only) |
| One-liner clone + use | ✅ `cp -Rf . .claude/skills/msr-gstack` |

**Topics**: `molten-salt-reactor` · `msr` · `nuclear-engineering` · `ai-agents`
· `multi-agent-system` · `claude-code` · `gstack` · `thorium` · `tmsr`
