# msr-gstack: Requirements and Constraints

This document is the authoritative reference for AI agents working with `msr-gstack`.
Read it before making any changes to skills, workflows, or documentation.

---

## Purpose

`msr-gstack` is a **collection of AI agent skill definitions** that models the complete
organizational structure of a **Thorium Molten Salt Reactor (TMSR) development company**.

It does **not** contain reactor simulation code, hardware specifications, safety-critical
control software, or classified nuclear material.

The organizational model has three functional layers and an infrastructure base:

### People

**Decision-Making Experts** — five specialists who provide authoritative technical judgements:
1. **Neutronics Expert** — criticality, breeding, reactivity coefficients, shutdown margins
2. **Thermal-Hydraulics Expert** — temperatures, flow, decay heat removal, freeze margins
3. **Salt Chemistry Expert** — fluoride salt purification, impurity control, redox chemistry
4. **Power Generation Expert** — power cycle selection, turbine sizing, grid interface
5. **Reactor Safety Expert** — defense-in-depth, accident sequences, licensing strategy

**Execution — Robot Fleet** — performs all physical workshop activities:
- Component fabrication, testing, integration
- System commissioning and continuous monitoring
- Decommissioning of retired hardware

**Main Boss** — oversees and integrates both layers; arbitrates expert conflicts;
manages funding and organizational priorities.

### Infrastructure

**Workshop**: Facility for fabrication, testing, integration, commissioning, and monitoring.
**Tools**: Fabrication, Testing, Integration, Commissioning, Control, Monitoring, Decommissioning tools.
**Data-Store**:
- *External sources*: Literature (ORNL MSR archives, academic papers)
- *Internal sources*:
  - Office communications: Decision-making notes
  - Workshop communications: Engineering and execution notes

### Funding

Resource allocation across decision-making staff, robot fleet, workshop infrastructure,
and data-store maintenance.

---

## High-Level Goals

1. **Model the full TMSR company organization** — Skills cover all three layers (Boss,
   Decision-Making Experts, Robot Fleet Execution) and the infrastructure (Workshop,
   Tools, Data-Store, Funding).

2. **Enable domain-expert AI decisions** — Each decision-making expert skill produces
   structured GO / NO-GO / CONDITIONAL decisions, not just review findings.

3. **Gate robot fleet execution on expert approval** — The `execute-robot-fleet` skill
   enforces that no fabrication, testing, integration, commissioning, or decommissioning
   step proceeds without the relevant expert sign-offs.

4. **Maintain a complete data-store** — All decisions (office communications) and execution
   records (workshop communications) must be logged; `retro-rd` captures lessons learned.

5. **Integrate with the msr_data_layer MCP server** — When connected, skills can query
   ORNL archival documents and live plant sensor data as part of their workflows.

6. **Follow the gstack pattern** — Each SKILL.md is self-contained: YAML frontmatter,
   role definition, numbered workflow steps, domain checklists, and `AskUserQuestion`
   decision points.

---

## Out of Scope

The following are explicitly **not** in scope for this repository:

- Reactor simulation or neutronics calculations (use dedicated codes: OpenMC, SCALE, SERPENT)
- Hardware design (see `msr_hardware_design` repo)
- Safety-critical control software
- Any export-controlled or classified nuclear information
- Nuclear material safeguards data or classified enrichment parameters
- Adding non-MSR domain skills (e.g., LWR, fusion, wind energy)
- Auto-executing any skill output without human review

---

## Safety and Compliance Constraints

**CRITICAL — Read before making any changes:**

1. **No classified information.** Do not add, reference, or link to any classified nuclear
   material, export-controlled technical data, or information restricted under national
   security regulations (e.g., ITAR, EAR, UK OGSSI, or equivalent).

2. **No nuclear weapons material.** Skills may discuss U-233 safeguards and proliferation
   risks *academically* (as safety analysts do), but must never provide design guidance,
   enrichment pathways, or material acquisition strategies for weapons.

3. **Outputs are advisory only.** Every skill produces findings for human review.
   No skill output should be automatically applied to a safety analysis, licensing document,
   or reactor design without qualified human engineer review.

4. **BeF₂ and HF safety context.** Skills reference beryllium and hydrofluoric acid handling
   because MSR operations involve these hazards. Any procedure described is for review and
   gap identification — not operational instruction.

---

## Skill Format Requirements

Every `SKILL.md` must:

1. Start with YAML frontmatter:
   ```yaml
   ---
   name: <skill-name>
   version: 1.0.0
   description: |
     <one-paragraph description>
   allowed-tools:
     - Read
     - Grep
     - Glob
     - Bash
     - AskUserQuestion
   ---
   ```

2. Define the agent's expert identity (who they are, what they care about)
3. Provide a numbered workflow (Step 1, Step 2, ...)
4. Use domain-specific checklists with `- [ ]` items
5. Use `AskUserQuestion` for decisions requiring human input (format must match template)
6. Classify findings as **CRITICAL / SIGNIFICANT / MINOR** (or role-specific equivalents)
7. End with an **Important Rules** section

---

## Technology Stack

This repository contains **Markdown files only**. No code dependencies.

| Component | Technology |
|-----------|-----------|
| Skill definitions | Markdown (GitHub-flavored) with YAML frontmatter |
| Agent framework | gstack pattern (https://github.com/garrytan/gstack) |
| MCP integration | `msr_data_layer` MCP server (separate repo) |
| CI/CD | GitHub Actions (markdown linting, link checking) |
| Hosting | GitHub |

---

## Versioning

- Current version: `1.0.0`
- All skills share the same version number; bump together on breaking changes.
- Breaking change = any change to the YAML frontmatter schema or `AskUserQuestion` format.

---

## Related Repositories

| Repo | Purpose |
|------|---------|
| `pranavkantgaur/msr_data_layer` | MCP server: RAG over ORNL MSR docs + live plant sensor data |
| `garrytan/gstack` | The gstack multi-agent pattern this repo is modeled on |
