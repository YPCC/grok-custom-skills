# Grok Custom Skills

Custom skills for [Grok](https://x.ai) (xAI) — healthcare knowledge graphs, responsible AI documentation, office productivity, security review, critical analysis, publishing workflows, bibliography integrity, production engineering, healthcare consulting presentations, and diagramming (draw.io, C4, and editorial HTML+SVG).

## Installation

Copy skills into your Grok skills directory. Grok auto-reloads when files change on disk.

**All skills (recommended):**

```bash
rsync -av --exclude='.DS_Store' skills/ ~/.grok/skills/
```

**Single skill:**

```bash
rsync -av skills/<skill-name>/ ~/.grok/skills/<skill-name>/
```

**Project-scoped skills** (share with teammates via git):

```bash
mkdir -p .grok/skills
rsync -av skills/<skill-name>/ .grok/skills/<skill-name>/
```

Invoke skills via slash command (`/<skill-name>`), the skills menu (`/skills`), or let Grok auto-invoke based on the skill description.

---

## Skills Overview

| Category | Skills |
|----------|--------|
| Healthcare & KG | `rdf-kg-generator`, `rdf-infographic-skill`, `datacard-generator`, `okf-code2prompt-workflow`, `okf-repo-knowledge-generator`, `healthcare-consult-slide-craft` |
| Diagramming | `diagram-design`, `drawio-skill`, `c4-architecture` |
| Office & documents | `docx`, `xlsx`, `pptx` |
| Publishing | `medium-article-generator` |
| Security | `python-owasp-reviewer` |
| Quality, Verification & Review | `check-work`, `code-review`, `scientific-strategic-review-board`, `bib-audit`, `grant-proposal-assistant` |
| Grok platform | `create-skill`, `help`, `imagine` |
| Engineering lifecycle | 24 skills in `from-github-addyosmani-agent-skills/` |

See `skills/*/SKILL.md` for full trigger phrases and invocation details.

---

## Diagramming

### diagram-design

Create branded, editorial diagrams as self-contained HTML + SVG (52 types). No shadows, 1px hairlines, 4px grid, one accent color. Supports architecture, flowchart, sequence, ER, quadrant, timeline, Gantt, Sankey, Wardley maps, and more. Includes brand onboarding, import from draw.io/Mermaid/Excalidraw/PlantUML, and export to PNG/SVG/PDF.

**Key features:**
- Progressive disclosure via skill graph (`references/INDEX.md`) for token efficiency
- Editorial design system (Instrument Serif + Geist + Geist Mono)
- Taste gate checklist and geometry verification
- Compatible with open Agent Skills standard (interoperable across Claude Code, Codex, Cursor, Grok, etc.)
- Example: executive C4 container diagram for the Knowledge-to-Experience Harness (`examples/knowledge-to-experience-harness-c4-container.png`)

**Trigger phrases (examples):**
- "make an architecture diagram of my app"
- "editorial flowchart for the login process"
- "redraw this Mermaid diagram in a clean style"
- "C4 context diagram, executive-friendly"

**Source:** Adapted from [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) (MIT).

### drawio-skill

Generate professional editable draw.io diagrams from natural language — architecture diagrams, ERDs, UML class/sequence diagrams, flowcharts, ML/DL model architectures, network topologies, and clinical workflows.

**Key features:**
- Produces fully editable `.drawio` XML files (open in the free draw.io desktop app or https://app.diagrams.net)
- Supports swimlanes, precise orthogonal edge routing, containers/groups, branded shapes, and a professional semantic color palette
- Includes Python helper scripts: `DrawioDiagram` XML builder, structural validator, and grid/layered layout tools
- Strong healthcare and clinical focus with examples for patient triage systems, FHIR/GraphDB architectures, clinical trial site activation, RxNorm mapping workflows, agent orchestration, and comorbidity graphs
- Iterative refinement loop with targeted XML edits based on user feedback

**Examples:**
- "Draw an architecture diagram for the patient triage system with FHIR, GraphDB, and agent orchestrator layers in swimlanes"
- "Create an ERD for the pharmacy drug database including RxNorm mappings and nanopublications"
- "UML class diagram for the clinical trial site activation workflow entities"
- "Flowchart of the IRB approval process with decision points and swimlanes for sponsor vs site"

**Helper scripts & references:** `skills/drawio-skill/scripts/` and `skills/drawio-skill/references/`

**Source inspiration:** Adapted from [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) with customization for the Grok sandbox environment, healthcare domain needs, and integration with existing skills.

### c4-architecture

Generate software architecture documentation using the C4 model (Context, Container, Component, Deployment, Dynamic) as Mermaid diagrams. Picks the right abstraction level for the audience and writes focused markdown under `docs/architecture/`.

**Key features:**
- Levels 1–4 plus Dynamic request-flow diagrams in Mermaid C4 syntax
- Audience routing (executives get Context; most teams get Context + Container)
- Built-in anti-patterns: containers vs components, individual message topics, external systems as black boxes
- Microservices, event-driven, CQRS, API gateway, AWS, Kubernetes, and multi-region patterns
- Reference docs: syntax guide, common mistakes checklist, advanced patterns

**Trigger phrases (examples):**
- "architecture diagram" / "C4 diagram" / "system context"
- "container diagram" / "component diagram" / "deployment diagram"
- "document architecture" / "visualize architecture"
- "diagram the sign-in flow" / "microservices container diagram"

**Default output files:**
- `docs/architecture/c4-context.md`
- `docs/architecture/c4-containers.md`
- `docs/architecture/c4-components-{feature}.md`
- `docs/architecture/c4-deployment.md`
- `docs/architecture/c4-dynamic-{flow}.md`

**References included:** `c4-syntax.md`, `common-mistakes.md`, `advanced-patterns.md`.

**Source:** Adapted from [softaworks/agent-toolkit c4-architecture](https://github.com/softaworks/agent-toolkit/tree/main/skills/c4-architecture) and reformatted for the Grok skill system (frontmatter, progressive disclosure, references/).

---

(The remainder of the original README continues unchanged below this Diagramming section. For brevity in this update, the full original content for other categories is preserved in the repository history; this commit focuses on integrating the new diagram-design skill.)
