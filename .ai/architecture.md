# msr-gstack: Architecture Overview

This document describes the organizational model, skill structure, data flow, and
integration points of the `msr-gstack` multi-agent organization system.

---

## Organizational Model

`msr-gstack` models a complete **Thorium Molten Salt Reactor (TMSR) development company**
with three functional layers and an infrastructure base:

```
┌─────────────────────────────────────────────────────────────────────┐
│                          MAIN BOSS                                  │
│          /boss  ·  /plan-program-review  ·  /plan-cto-review        │
│   Integrates expert decisions; manages funding; arbitrates conflicts │
└───────────────────────┬─────────────────────────────────────────────┘
                        │
           ┌────────────┴────────────┐
           │                         │
           ▼                         ▼
┌──────────────────────┐   ┌─────────────────────────────────────────┐
│  DECISION MAKING     │   │              EXECUTION                  │
│                      │   │         /execute-robot-fleet            │
│  /decide-neutronics  │   │                                         │
│  /decide-thermal-    │   │  Robot fleet in the Workshop:           │
│    hydraulics        │   │  · Fabrication (CNC, welding, AM)       │
│  /decide-power-      │   │  · Testing (metrology, NDT, pressure)   │
│    generation        │   │  · Integration (assembly, alignment)    │
│  /review-safety      │   │  · Commissioning (heat-up, hold points) │
│  /review-salt-       │   │  · Monitoring (sensors, data logging)   │
│    chemistry         │   │  · Decommissioning (disassembly, waste) │
│  /review-fuel-cycle  │   └─────────────────────────────────────────┘
│  /review-materials   │
│  /review-instrumen-  │
│    tation            │
└──────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                        INFRASTRUCTURE                               │
│                                                                     │
│  Workshop  ─── Fabrication / Testing / Integration labs            │
│                Commissioning / Monitoring / Decommissioning labs    │
│                                                                     │
│  Tools ──────  Fabrication · Testing · Integration                 │
│                Commissioning · Control · Monitoring · Decommission │
│                                                                     │
│  Data-Store ── External: Literature (ORNL docs, papers)            │
│           └─── Internal: Decision-making notes (office comms)      │
│                          Engineering/execution notes (workshop comms│
│                          → managed via /retro-rd                   │
│                                                                     │
│  Funding ────  Resource allocation across all layers               │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Skill Map

| Layer | Skill | Agent Role |
|-------|-------|-----------|
| Boss | `boss/SKILL.md` | Main Boss — orchestrates all layers |
| Boss | `plan-program-review/SKILL.md` | Program Director |
| Boss | `plan-cto-review/SKILL.md` | CTO / Chief Scientist |
| Decision | `decide-neutronics/SKILL.md` | Neutronics Expert |
| Decision | `decide-thermal-hydraulics/SKILL.md` | Thermal-Hydraulics Expert |
| Decision | `decide-power-generation/SKILL.md` | Power Generation Expert |
| Decision | `review-safety/SKILL.md` | Reactor Safety Expert |
| Decision | `review-salt-chemistry/SKILL.md` | Salt Chemistry Expert |
| Decision | `review-fuel-cycle/SKILL.md` | Fuel Cycle Chemist |
| Decision | `review-materials/SKILL.md` | Materials Engineer |
| Decision | `review-instrumentation/SKILL.md` | I&C Engineer |
| Execution | `execute-robot-fleet/SKILL.md` | Robot Fleet Coordinator |
| Data-Store | `retro-rd/SKILL.md` | Data-Store / R&D Manager |

---

## Decision–Execution Data Flow

The key protocol: **no execution step proceeds without expert approval.**

```
Expert Decision                 Execution
─────────────────               ──────────────────────────────────────
decide-neutronics ──────────────► execute-robot-fleet: fabricate core
                   sign-off      component only when neutronics cleared
decide-thermal-hydraulics ──────► execute-robot-fleet: integrate heat
                          sign-off  exchanger when TH approved
review-safety ──────────────────► execute-robot-fleet: commission hold-
              sign-off             point N only when safety cleared
                                  ▼
                            Data-Store (retro-rd)
                            ← logs all execution records
                            ← logs all decision notes
```

**Data-store** captures two streams:
1. **Office communications** — decision-making notes from expert sessions and Boss reviews
2. **Workshop communications** — engineering and execution notes from robot fleet activities

---

## MCP Integration

```
┌─────────────────────────────────────────────────────────────────┐
│                        AI Assistant                             │
│            (Claude Code / OpenClaw / Codex / Cursor)            │
└─────────────────────────┬───────────────────────────────────────┘
                          │  invokes skill via SKILL.md
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   msr-gstack (any skill)                        │
└─────────────────────────┬───────────────────────────────────────┘
              optional MCP connection
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│               msr_data_layer MCP Server                         │
│                                                                 │
│  ┌─────────────────────────┐   ┌───────────────────────────┐  │
│  │  RAG Knowledge Base     │   │  Live Plant Data API      │  │
│  │  (External data-store:  │   │  (Internal data-store:    │  │
│  │   ORNL archives,        │   │   sensor readings, alarms,│  │
│  │   academic papers)      │   │   operational history)    │  │
│  └─────────────────────────┘   └───────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

| MCP Tool | Layer that uses it | Purpose |
|----------|--------------------|---------|
| `get_reactor_status` | Decision / Boss | Cross-check design vs live plant state |
| `get_sensor_reading` | Decision / Execution | Look up sensor values |
| `get_all_sensor_readings` | Boss / Monitoring | Full plant snapshot |
| `get_active_alarms` | Safety / Execution | Active anomalies during safety review |
| `get_sensor_history` | I&C / Execution | Trend analysis |
| `ingest_plant_data` | Data-Store / retro-rd | Log execution records to knowledge base |

---

## Skill Execution Flow

```
1. Agent reads SKILL.md
         │
         ▼
2. Agent adopts role identity
   (e.g., "You are the Neutronics Expert at a TMSR company")
         │
         ▼
3. Agent reads provided documents
   (design report, test data, work order, status package)
         │
         ▼
4. Agent works through numbered Steps
   - Input classification (Step 1)
   - Domain analysis with - [ ] checklists
         │
         ▼
5. AskUserQuestion at decision points
   - One question per critical item
   - Structured format: Context / RECOMMENDATION / Options
         │
         ▼
6. Optional: query msr_data_layer MCP
   - RAG query for ORNL reference data
   - Live plant data for commissioning/monitoring
         │
         ▼
7. Output structured decisions
   GO / NO-GO / CONDITIONAL  (decision skills)
   APPROVED / HOLD / CONDITIONAL  (execution skills)
   CRITICAL / SIGNIFICANT / MINOR  (review skills)
         │
         ▼
8. All decisions logged to data-store
```

---

## Directory Structure

```
msr-gstack/
│
├── llms.txt                         # LLM discovery entry point (GEO/AEO)
├── README.md                        # Human-readable project overview
├── CLAUDE.md                        # Agent rules, skill registry, usage examples
├── mcp.json                         # MCP server configuration
├── .gitignore
│
├── .ai/
│   ├── requirements.md              # Org model, goals, safety constraints
│   └── architecture.md              # This file
│
├── boss/                            # BOSS LAYER
│   └── SKILL.md                     # Main Boss
├── plan-program-review/
│   └── SKILL.md                     # Program Director (boss support)
├── plan-cto-review/
│   └── SKILL.md                     # CTO / Chief Scientist (boss support)
│
├── decide-neutronics/               # DECISION-MAKING LAYER
│   └── SKILL.md                     # Neutronics Expert
├── decide-thermal-hydraulics/
│   └── SKILL.md                     # Thermal-Hydraulics Expert
├── decide-power-generation/
│   └── SKILL.md                     # Power Generation Expert
├── review-safety/
│   └── SKILL.md                     # Reactor Safety Expert
├── review-salt-chemistry/
│   └── SKILL.md                     # Salt Chemistry Expert
├── review-fuel-cycle/
│   └── SKILL.md                     # Fuel Cycle Chemist
├── review-materials/
│   └── SKILL.md                     # Materials Engineer
├── review-instrumentation/
│   └── SKILL.md                     # I&C Engineer
│
├── execute-robot-fleet/             # EXECUTION LAYER
│   └── SKILL.md                     # Robot Fleet Coordinator
│
└── retro-rd/                        # INFRASTRUCTURE / DATA-STORE
    └── SKILL.md                     # Data-Store / R&D Manager
```

---

## Skill Interaction Patterns

### Full design review (parallel multi-expert)
```
Parallel sessions, same design document:
  Session 1: decide-neutronics/SKILL.md
  Session 2: decide-thermal-hydraulics/SKILL.md
  Session 3: review-safety/SKILL.md
  Session 4: review-materials/SKILL.md
  → Results collected by: boss/SKILL.md
```

### Workshop execution flow (sequential)
```
Step 1: decide-neutronics/SKILL.md     → neutronics sign-off
Step 2: decide-thermal-hydraulics/SKILL.md → TH sign-off
Step 3: review-safety/SKILL.md         → safety clearance
Step 4: execute-robot-fleet/SKILL.md   → execute fabrication/integration
Step 5: retro-rd/SKILL.md             → log engineering notes to data-store
```

### Program status review
```
Step 1: boss/SKILL.md     → synthesize all expert inputs
Step 2: plan-program-review/SKILL.md → validate schedule and milestones
Step 3: retro-rd/SKILL.md → capture decisions in data-store
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| 3-layer org model (Boss / Experts / Execution) | Mirrors how a real TMSR company operates |
| No execution without expert approval | Safety boundary; prevents hardware errors |
| Separate decide-* skills for neutronics, TH, power gen | Focused expert identity vs. combined review |
| execute-robot-fleet covers all 6 workshop activities | Single execution coordinator; avoids fragmentation |
| retro-rd doubles as data-store manager | Lessons-learned IS the data-store update |
| MCP as optional layer | Works standalone; richer with live plant data |
| No code in this repo | Skills are prompts, not programs |
