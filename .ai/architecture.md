# msr-gstack: Architecture Overview

This document describes the structure, data flow, and integration points of
the `msr-gstack` multi-agent organization system.

---

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        AI Assistant                             │
│            (Claude Code / OpenClaw / Codex / Cursor)            │
└─────────────────────────┬───────────────────────────────────────┘
                          │  invokes skill via SKILL.md
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      msr-gstack                                 │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │
│  │ plan-program-    │  │ plan-cto-review/  │  │  retro-rd/  │  │
│  │ review/SKILL.md  │  │ SKILL.md          │  │  SKILL.md   │  │
│  │ (Program Dir.)   │  │ (CTO/Chief Sci.)  │  │ (R&D Mgr.)  │  │
│  └──────────────────┘  └──────────────────┘  └─────────────┘  │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │
│  │ review-reactor-  │  │ review-safety/    │  │  review-    │  │
│  │ design/SKILL.md  │  │ SKILL.md          │  │  materials/ │  │
│  │ (Reactor Eng.)   │  │ (Safety Analyst)  │  │  SKILL.md   │  │
│  └──────────────────┘  └──────────────────┘  └─────────────┘  │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │
│  │ review-fuel-     │  │ review-salt-      │  │  review-    │  │
│  │ cycle/SKILL.md   │  │ chemistry/SKILL.md│  │  instrumen- │  │
│  │ (Fuel Cycle      │  │ (Salt Chem.       │  │  tation/    │  │
│  │  Chemist)        │  │  Expert)          │  │  SKILL.md   │  │
│  └──────────────────┘  └──────────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                          │
              optional MCP connection
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│               msr_data_layer MCP Server                         │
│                                                                 │
│  ┌─────────────────────────┐   ┌───────────────────────────┐  │
│  │  RAG Knowledge Base     │   │  Live Plant Data API      │  │
│  │  (ORNL MSR archives,    │   │  (sensor readings, alarms, │  │
│  │   academic papers)      │   │   operational history)     │  │
│  └─────────────────────────┘   └───────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Skill Execution Flow

When an agent invokes a skill, it follows this sequence:

```
1. Agent reads SKILL.md
         │
         ▼
2. Agent adopts expert identity
   (e.g., "You are a senior Safety Analyst...")
         │
         ▼
3. Agent reads provided document(s)
   (design report, SAR, test data, etc.)
         │
         ▼
4. Agent works through numbered Steps
   - Scope identification (Step 1)
   - Technical analysis (Steps 2–N)
   - Checklist evaluation (- [ ] items)
         │
         ▼
5. AskUserQuestion at decision points
   - One question per critical item
   - Structured format with RECOMMENDATION
         │
         ▼
6. Optional: query msr_data_layer MCP
   - get_reactor_status, get_sensor_reading
   - RAG query for ORNL reference data
         │
         ▼
7. Output findings classified by severity
   (CRITICAL / SIGNIFICANT / MINOR)
         │
         ▼
8. Summary section
```

---

## Directory Structure

```
msr-gstack/
│
├── llms.txt                      # LLM discovery entry point (GEO/AEO)
├── README.md                     # Human-readable project overview
├── CLAUDE.md                     # Agent rules, skill registry, usage examples
├── mcp.json                      # MCP server configuration
├── .gitignore
│
├── .ai/
│   ├── requirements.md           # Goals, out-of-scope, safety constraints
│   └── architecture.md           # This file
│
├── plan-program-review/
│   └── SKILL.md                  # Program Director skill
├── plan-cto-review/
│   └── SKILL.md                  # CTO / Chief Scientist skill
├── review-reactor-design/
│   └── SKILL.md                  # Reactor Design Engineer skill
├── review-safety/
│   └── SKILL.md                  # Safety Analyst skill
├── review-materials/
│   └── SKILL.md                  # Materials Engineer skill
├── review-fuel-cycle/
│   └── SKILL.md                  # Fuel Cycle Chemist skill
├── review-salt-chemistry/
│   └── SKILL.md                  # Molten Salt Technology Expert skill
├── review-instrumentation/
│   └── SKILL.md                  # I&C Engineer skill
└── retro-rd/
    └── SKILL.md                  # R&D Program Manager skill
```

---

## Skill Format

Each `SKILL.md` is structured as follows:

```
┌─────────────────────────────────┐
│  YAML Frontmatter               │
│  (name, version, description,   │
│   allowed-tools)                │
├─────────────────────────────────┤
│  Role Definition                │
│  (expert identity, concerns)    │
├─────────────────────────────────┤
│  Step 1: Scope identification   │
│  Step 2: Primary analysis       │
│  Step 3: Secondary analysis     │
│  ...                            │
│  Step N: Output Findings        │
├─────────────────────────────────┤
│  Important Rules                │
└─────────────────────────────────┘
```

---

## MCP Integration

When the `msr_data_layer` MCP server is running and connected, skills can use
these tools during their review workflows:

| MCP Tool | When skills use it |
|----------|--------------------|
| `get_reactor_status` | Cross-check design parameters against live plant state |
| `get_sensor_reading` | Look up specific sensor values for context |
| `get_all_sensor_readings` | Get full plant snapshot for retrospectives |
| `get_active_alarms` | Check for active anomalies during safety review |
| `get_sensor_history` | Review trends for instrumentation analysis |
| `ingest_plant_data` | Store reviewed findings in the knowledge base |

MCP server setup: see `mcp.json` in this repo root and
https://github.com/pranavkantgaur/msr_data_layer for server installation.

---

## Skill Interaction Patterns

### Single-skill review (most common)
```
User: "Review this neutronics report"
  → Invoke: review-reactor-design/SKILL.md
```

### Parallel multi-skill review (advanced)
```
User: "Full design review of this SAR chapter"
  → Session 1: review-reactor-design/SKILL.md
  → Session 2: review-safety/SKILL.md
  → Session 3: review-materials/SKILL.md
  (run simultaneously in three separate Claude sessions)
```

### Sequential program review (program management)
```
Step 1: plan-program-review/SKILL.md  → identify strategic gaps
Step 2: plan-cto-review/SKILL.md      → validate technical choices
Step 3: retro-rd/SKILL.md             → capture lessons from prior phases
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| One SKILL.md per role | Keeps expert identity focused; avoids generalist mode |
| `AskUserQuestion` at decisions | Human stays in the loop for safety-relevant choices |
| Severity classification | Consistent CRITICAL/SIGNIFICANT/MINOR triage |
| No code in this repo | Skills are prompts, not programs; zero dependency risk |
| MCP as optional layer | Works without MCP; richer with it |
| gstack pattern | Battle-tested multi-agent framework with known properties |
