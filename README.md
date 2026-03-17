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

## The MSR Organization

Nine domain-specific agent skills, each representing a key role in an MSR development company:

| Skill | Role | What it does |
|-------|------|--------------|
| `/plan-program-review` | Program Director | Strategic plan review: milestones, roadmap, phase gating, licensing timelines |
| `/plan-cto-review` | CTO / Chief Scientist | Technical strategy review: reactor architecture, R&D prioritization, technology readiness |
| `/review-reactor-design` | Reactor Design Engineer | Core design review: neutronics, thermal-hydraulics, structural design |
| `/review-safety` | Safety Analyst | Safety analysis review: defense-in-depth, accident sequences, tritium, licensing strategy |
| `/review-materials` | Materials Engineer | Materials review: alloy corrosion, irradiation embrittlement, graphite lifetime |
| `/review-fuel-cycle` | Fuel Cycle Chemist | Fuel cycle review: Th-U breeding, Pa-233 management, pyro-processing, safeguards |
| `/review-salt-chemistry` | Molten Salt Technology Expert | Salt chemistry review: purification, impurity control, handling systems, monitoring |
| `/review-instrumentation` | I&C Engineer | I&C review: sensor selection, safety systems, tritium measurement, trip logic |
| `/retro-rd` | R&D Program Manager | R&D retrospective: lessons learned, knowledge transfer, program health |

---

## Domain Coverage

The skills cover the full R&D scope of a TMSR development program:

### Th–U Fuel Cycle
Closed thorium fuel cycle via pyro-processing. Pa-233 management for U-233 breeding optimization.
Fission product control (noble gases, lanthanides, noble metals). Nuclear material safeguards.

### Materials Development
- **Structural alloys**: Nickel-based alloys (Hastelloy N / modified), corrosion and irradiation data
- **Graphite moderator**: Irradiation dimensional change, corrosion resistance, lifetime
- **Carbon-carbon composites**: High-temperature performance, TRL assessment
- **Fluoride salts**: Purification, impurity control, redox chemistry

### Reactor Engineering
Core design for both **liquid-fuel (LF)** and **solid-fuel (SF)** MSR types.
Neutronics (breeding ratio, reactivity feedback, Xe control).
Thermal-hydraulics (peak temperatures, natural circulation, freeze margins).
Safety analysis (passive safety claims, defense-in-depth, regulatory licensing).

### Supporting Technologies
- **Instrumentation & Control**: High-temperature sensors, salt-compatible materials, monitoring
- **Tritium Management**: Generation, permeation, control, effluent monitoring
- **Salt Handling Systems**: Purification, storage, transfer, emergency drainage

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
Use these skills for MSR domain expert reviews:
- /plan-program-review: .claude/skills/msr-gstack/plan-program-review/SKILL.md
- /plan-cto-review: .claude/skills/msr-gstack/plan-cto-review/SKILL.md
- /review-reactor-design: .claude/skills/msr-gstack/review-reactor-design/SKILL.md
- /review-safety: .claude/skills/msr-gstack/review-safety/SKILL.md
- /review-materials: .claude/skills/msr-gstack/review-materials/SKILL.md
- /review-fuel-cycle: .claude/skills/msr-gstack/review-fuel-cycle/SKILL.md
- /review-salt-chemistry: .claude/skills/msr-gstack/review-salt-chemistry/SKILL.md
- /review-instrumentation: .claude/skills/msr-gstack/review-instrumentation/SKILL.md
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
