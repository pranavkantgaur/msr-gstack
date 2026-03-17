# msr-gstack: Requirements and Constraints

This document is the authoritative reference for AI agents working with `msr-gstack`.
Read it before making any changes to skills, workflows, or documentation.

---

## Purpose

`msr-gstack` is a **read-only collection of AI agent skill definitions** for companies
developing Molten Salt Reactor (MSR) systems with a focus on thorium energy utilization.

It does **not** contain reactor simulation code, hardware specifications, safety-critical
control software, or classified nuclear material.

---

## High-Level Goals

1. **Enable domain-expert AI reviews** — Give any AI assistant the structured identity,
   checklist, and decision workflow of a specific MSR engineering expert.

2. **Cover the full TMSR R&D scope** — Skills span all key areas of the SINAP TMSR
   Pioneer Program: fuel cycle, materials, reactor design, safety, salt chemistry,
   instrumentation, and program management.

3. **Integrate with the msr_data_layer MCP server** — When the `msr_data_layer` MCP
   server is connected, skills can query ORNL archival documents and live plant sensor
   data as part of their review workflows.

4. **Follow the gstack pattern** — Each SKILL.md is self-contained: YAML frontmatter,
   role definition, numbered workflow steps, domain checklists, severity classification,
   and `AskUserQuestion` decision points.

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
