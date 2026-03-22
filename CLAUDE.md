# msr-gstack: MSR Multi-Agent Organization System

> **Agent quick-start**: Clone this repo, copy skills into your project with
> `cp -Rf . .claude/skills/msr-gstack`, then invoke any skill by pointing Claude at
> the relevant `SKILL.md`. No build step, no dependencies.

This repository contains a set of domain-specific AI agent skills for companies developing
**Molten Salt Reactor (MSR)** systems with a focus on thorium energy utilization.

The skills are modeled after the [gstack](https://github.com/garrytan/gstack) multi-agent
framework pattern: each skill gives an AI assistant a specific expert identity and structured
workflow for reviewing, planning, or retrospecting on MSR R&D work.

## Agent Usage Instructions

### Invoke a skill (Claude Code)
Point Claude at the SKILL.md for the expert role you need:
```
Read the attached document using the role defined in
.claude/skills/msr-gstack/review-safety/SKILL.md
```

### Install all skills into a project
```bash
# Run from within the cloned msr-gstack directory
cp -Rf . .claude/skills/msr-gstack
```

Then add to your project's `CLAUDE.md`:
```markdown
## msr-gstack skills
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

### Enable MCP data layer (optional — enriches reviews with ORNL reference data)
```bash
git clone https://github.com/pranavkantgaur/msr_data_layer ../msr_data_layer
cd ../msr_data_layer && pip install -r requirements_mcp.txt
# mcp.json in this repo is already configured; return and start working
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Skills | Markdown with YAML frontmatter (gstack pattern) |
| MCP integration | `msr_data_layer` Python server (stdio JSON-RPC 2.0) |
| CI | GitHub Actions |
| Dependencies | None — this repo is Markdown-only |

## Grounding Documents (read before modifying this repo)

- `.ai/requirements.md` — goals, out-of-scope items, safety constraints
- `.ai/architecture.md` — system overview, data flow, skill format spec

## Style Rules for Agents

1. **Do not add non-MSR skills.** Scoped to TMSR/MSR domain only.
2. **Do not add code.** Skills are Markdown prompts, not programs.
3. **Match the SKILL.md format exactly** — see `.ai/requirements.md`.
4. **One `AskUserQuestion` per critical finding.** Never batch safety-critical items.
5. **Severity classification is mandatory.** CRITICAL / SIGNIFICANT / MINOR.
6. **No classified or export-controlled information.** See `.ai/requirements.md`.

## Available Skills

Skills are organized by the three layers of the TMSR company organizational model:

### Boss Layer

| Skill | Role | What it does |
|-------|------|--------------|
| `/boss` | Main Boss | Orchestrates decision-makers + robot fleet; manages funding, data-store, conflict resolution |
| `/plan-program-review` | Program Director | Strategic plan review: milestones, roadmap, phase gating, licensing timelines, resource allocation |
| `/plan-cto-review` | CTO / Chief Scientist | Technical strategy review: reactor architecture, technology readiness, R&D prioritization |

### Decision-Making Layer (Expert Specialists)

| Skill | Role | What it does |
|-------|------|--------------|
| `/decide-neutronics` | Neutronics Expert | k_eff, reactivity coefficients, breeding ratios, shutdown margins, hardware neutronics sign-off |
| `/decide-thermal-hydraulics` | Thermal-Hydraulics Expert | Peak temperatures, freeze margins, natural circulation, decay heat removal, TH sign-off |
| `/decide-power-generation` | Power Generation Expert | Power cycle selection, turbine sizing, grid interface, BoP sign-off |
| `/review-safety` | Reactor Safety Expert | Defense-in-depth, accident sequences, passive safety claims, tritium, licensing |
| `/review-salt-chemistry` | Salt Chemistry Expert | Purification procedures, impurity limits, salt handling systems, online monitoring |
| `/review-fuel-cycle` | Fuel Cycle Chemist | Th-U breeding, Pa-233 management, fission product removal, pyro-processing, safeguards |
| `/review-materials` | Materials Engineer | Alloy corrosion, irradiation embrittlement, graphite lifetime, salt compatibility |
| `/review-instrumentation` | I&C Engineer | Sensor selection, reactor monitoring, safety I&C, tritium measurement, trip logic |
| `/analyse-economics` | Economics & Financing Analyst | LCOE, capital cost, financing structure, construction risk, policy mechanisms, MSR economic advantages |

### Execution Layer

| Skill | Role | What it does |
|-------|------|--------------|
| `/execute-robot-fleet` | Robot Fleet Coordinator | Orchestrates fabrication, testing, integration, commissioning, monitoring, decommissioning |

### Infrastructure / Data-Store

| Skill | Role | What it does |
|-------|------|--------------|
| `/retro-rd` | Data-Store Manager / R&D Program Manager | R&D retrospective: lessons learned, decision notes, engineering records, knowledge transfer |

## Skill Locations

```
msr-gstack/
├── boss/                        # /boss skill (Main Boss)
│   └── SKILL.md
├── plan-program-review/         # /plan-program-review skill (Program Director)
│   └── SKILL.md
├── plan-cto-review/             # /plan-cto-review skill (CTO / Chief Scientist)
│   └── SKILL.md
├── decide-neutronics/           # /decide-neutronics skill (Neutronics Expert)
│   └── SKILL.md
├── decide-thermal-hydraulics/   # /decide-thermal-hydraulics skill (TH Expert)
│   └── SKILL.md
├── decide-power-generation/     # /decide-power-generation skill (Power Gen Expert)
│   └── SKILL.md
├── review-safety/               # /review-safety skill (Reactor Safety Expert)
│   └── SKILL.md
├── review-salt-chemistry/       # /review-salt-chemistry skill (Salt Chemistry Expert)
│   └── SKILL.md
├── review-fuel-cycle/           # /review-fuel-cycle skill (Fuel Cycle Chemist)
│   └── SKILL.md
├── review-materials/            # /review-materials skill (Materials Engineer)
│   └── SKILL.md
├── review-instrumentation/      # /review-instrumentation skill (I&C Engineer)
│   └── SKILL.md
├── execute-robot-fleet/         # /execute-robot-fleet skill (Robot Fleet Coordinator)
│   └── SKILL.md
├── retro-rd/                    # /retro-rd skill (Data-Store / R&D Manager)
│   └── SKILL.md
├── analyse-economics/           # /analyse-economics skill (Economics & Financing Analyst)
│   └── SKILL.md
└── review-reactor-design/       # legacy combined neutronics+TH review
    └── SKILL.md
```

## Install as Claude Code Skills

To use these skills with Claude Code, copy this repository into your project's skills directory:

```bash
# Run from within the cloned msr-gstack directory
cp -Rf . .claude/skills/msr-gstack
```

Then reference the appropriate SKILL.md when you want a specialist mode. For example, to
invoke the safety analyst on a document named `SAR-chapter5.md`:

> Read SAR-chapter5.md using the role defined in .claude/skills/msr-gstack/review-safety/SKILL.md

## Domain Context

These skills are designed for organizations working on **Thorium Molten Salt Reactor (TMSR)**
systems, covering the key R&D areas identified in the SINAP TMSR Pioneer Program:

- **Th-U Fuel Cycle**: Closed thorium fuel cycle via pyro-processing, Pa-233 management,
  U-233 breeding optimization, and fission product control
- **Materials Development**: Nickel-based structural alloys, nuclear graphite, carbon-carbon
  composites, and fluoride salt chemistry
- **Reactor Engineering**: Core design for both liquid-fuel (LF) and solid-fuel (SF) reactor
  types, neutronics, thermal-hydraulics, and safety analysis
- **Supporting Technologies**: Instrumentation and control for high-temperature salt service,
  tritium management, and molten salt handling systems

## How Each Skill Works

Each SKILL.md file:
1. Declares the agent's **identity and perspective** (which expert lens to apply)
2. Provides a **structured workflow** with numbered steps
3. Uses **AskUserQuestion** calls for decisions requiring human input
4. Classifies findings by **severity** (critical, significant, minor)
5. Ends with a **summary** of what was found

The skills are meant to be used one at a time — each gives the AI a single, focused expert
identity rather than a generalist mode. Combine multiple skills in parallel sessions to review
a design from multiple angles simultaneously.

## Data Layer Integration

These skills are designed to work alongside the
[msr_data_layer](https://github.com/pranavkantgaur/msr_data_layer) MCP server, which provides:
- RAG-based querying of ORNL MSR historical reports and academic literature
- Live plant sensor data access via MCP tools
- Operational data ingestion for knowledge base updates

When the msr_data_layer MCP server is connected, skills can invoke it to retrieve reference
data (e.g., "query the knowledge base for ORNL MSRE corrosion allowance data") as part of
their review workflows.
