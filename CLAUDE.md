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

Use these skills to invoke a specialist agent for specific MSR tasks:

| Skill | Role | What it does |
|-------|------|--------------|
| `/plan-program-review` | Program Director | Strategic plan review: milestones, roadmap, phase gating, licensing timelines, resource allocation |
| `/plan-cto-review` | CTO / Chief Scientist | Technical strategy review: reactor architecture, technology readiness, R&D prioritization, key assumptions |
| `/review-reactor-design` | Reactor Design Engineer | Core design review: neutronics, thermal-hydraulics, structural design, internal consistency |
| `/review-safety` | Safety Analyst | Safety analysis review: defense-in-depth, accident sequences, passive safety claims, tritium, licensing |
| `/review-materials` | Materials Engineer | Materials review: alloy corrosion, irradiation embrittlement, graphite lifetime, salt compatibility |
| `/review-fuel-cycle` | Fuel Cycle Chemist | Fuel cycle review: Th-U breeding, Pa-233 management, fission product removal, pyro-processing, safeguards |
| `/review-salt-chemistry` | Molten Salt Technology Expert | Salt chemistry review: purification procedures, impurity limits, handling systems, online monitoring |
| `/review-instrumentation` | I&C Engineer | I&C review: sensor selection, reactor monitoring, safety I&C, tritium measurement, trip logic |
| `/retro-rd` | R&D Program Manager | R&D retrospective: lessons learned, knowledge transfer, program health, forward priorities |

## Skill Locations

```
msr-gstack/
├── plan-program-review/     # /plan-program-review skill
│   └── SKILL.md
├── plan-cto-review/         # /plan-cto-review skill
│   └── SKILL.md
├── review-reactor-design/   # /review-reactor-design skill
│   └── SKILL.md
├── review-safety/           # /review-safety skill
│   └── SKILL.md
├── review-materials/        # /review-materials skill
│   └── SKILL.md
├── review-fuel-cycle/       # /review-fuel-cycle skill
│   └── SKILL.md
├── review-salt-chemistry/   # /review-salt-chemistry skill
│   └── SKILL.md
├── review-instrumentation/  # /review-instrumentation skill
│   └── SKILL.md
└── retro-rd/                # /retro-rd skill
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
