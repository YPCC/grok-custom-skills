---
name: c4-architecture
description: Generate software architecture documentation using C4 model Mermaid diagrams. Use when asked to create architecture diagrams, document system architecture, visualize software structure, create C4 diagrams, or generate context/container/component/deployment diagrams. Triggers include architecture diagram, C4 diagram, system context, container diagram, component diagram, deployment diagram, document architecture, visualize architecture.
metadata:
  type: workflow
  version: "1.0"
  source: https://github.com/softaworks/agent-toolkit/tree/main/skills/c4-architecture
---

# C4 Architecture Documentation

Generate software architecture documentation using C4 model diagrams in Mermaid syntax.

## Workflow

1. **Understand scope** — Determine which C4 level(s) are needed based on audience.
2. **Gather structure** — From the user's description, a repo, or a conversation, identify people, systems, containers, components, and relationships. Ask only if a missing actor or dependency would change the diagram.
3. **Generate diagrams** — Create Mermaid C4 diagrams at the right abstraction levels.
4. **Document** — Write diagrams to markdown with a title, short narrative, and a legend if colors or line styles are non-standard.
5. **Self-check** — Run the checklist in references/common-mistakes.md before delivering.

Default output location (unless the user specifies otherwise):

- `docs/architecture/c4-context.md`
- `docs/architecture/c4-containers.md`
- `docs/architecture/c4-components-{feature}.md`
- `docs/architecture/c4-deployment.md`
- `docs/architecture/c4-dynamic-{flow}.md`

When the user only wants diagrams in chat, emit fenced `mermaid` blocks. Do not invent deployable units or external systems the user did not mention.

## C4 Diagram Levels

| Level | Diagram Type | Audience | Shows | When to Create |
|-------|-------------|----------|-------|----------------|
| 1 | C4Context | Everyone | System + external actors | Always (required) |
| 2 | C4Container | Technical | Apps, databases, services | Always (required) |
| 3 | C4Component | Developers | Internal components | Only if it adds value |
| 4 | C4Deployment | DevOps | Infrastructure nodes | For production systems |
| - | C4Dynamic | Technical | Request flows (numbered) | For complex workflows |

Key insight: Context + Container diagrams are sufficient for most teams. Only create Component or Code diagrams when they genuinely add value.

## Audience-Appropriate Detail

| Audience | Recommended Diagrams |
|----------|---------------------|
| Executives | System Context only |
| Product Managers | Context + Container |
| Architects | Context + Container + key Components |
| Developers | All levels as needed |
| DevOps | Container + Deployment |

## Quick Start Templates

### System Context (Level 1)

```mermaid
C4Context
  title System Context - Workout Tracker

  Person(user, "User", "Tracks workouts and exercises")
  System(app, "Workout Tracker", "Vue PWA for tracking strength and CrossFit workouts")
  System_Ext(browser, "Web Browser", "Stores data in IndexedDB")

  Rel(user, app, "Uses")
  Rel(app, browser, "Persists data to", "IndexedDB")
```

### Container Diagram (Level 2)

```mermaid
C4Container
  title Container Diagram - Workout Tracker

  Person(user, "User", "Tracks workouts")

  Container_Boundary(app, "Workout Tracker PWA") {
    Container(spa, "SPA", "Vue 3, TypeScript", "Single-page application")
    Container(pinia, "State Management", "Pinia", "Manages application state")
    ContainerDb(indexeddb, "IndexedDB", "Dexie", "Local workout storage")
  }

  Rel(user, spa, "Uses")
  Rel(spa, pinia, "Reads/writes state")
  Rel(pinia, indexeddb, "Persists", "Dexie ORM")
```

### Component Diagram (Level 3)

```mermaid
C4Component
  title Component Diagram - Workout Feature

  Container(views, "Views", "Vue Router pages")

  Container_Boundary(workout, "Workout Feature") {
    Component(useWorkout, "useWorkout", "Composable", "Workout execution state")
    Component(useTimer, "useTimer", "Composable", "Timer state machine")
    Component(workoutRepo, "WorkoutRepository", "Dexie", "Workout persistence")
  }

  Rel(views, useWorkout, "Uses")
  Rel(useWorkout, useTimer, "Controls")
  Rel(useWorkout, workoutRepo, "Saves to")
```

### Dynamic Diagram (Request Flow)

```mermaid
C4Dynamic
  title Dynamic Diagram - User Sign In Flow

  ContainerDb(db, "Database", "PostgreSQL", "User credentials")
  Container(spa, "Single-Page App", "React", "Banking UI")

  Container_Boundary(api, "API Application") {
    Component(signIn, "Sign In Controller", "Express", "Auth endpoint")
    Component(security, "Security Service", "JWT", "Validates credentials")
  }

  Rel(spa, signIn, "1. Submit credentials", "JSON/HTTPS")
  Rel(signIn, security, "2. Validate")
  Rel(security, db, "3. Query user", "SQL")
```

### Deployment Diagram

```mermaid
C4Deployment
  title Deployment Diagram - Production

  Deployment_Node(browser, "Customer Browser", "Chrome/Firefox") {
    Container(spa, "SPA", "React", "Web application")
  }

  Deployment_Node(aws, "AWS Cloud", "us-east-1") {
    Deployment_Node(ecs, "ECS Cluster", "Fargate") {
      Container(api, "API Service", "Node.js", "REST API")
    }
    Deployment_Node(rds, "RDS", "db.r5.large") {
      ContainerDb(db, "Database", "PostgreSQL", "Application data")
    }
  }

  Rel(spa, api, "API calls", "HTTPS")
  Rel(api, db, "Reads/writes", "JDBC")
```

## Element Syntax (core)

People and systems:

```
Person(alias, "Label", "Description")
Person_Ext(alias, "Label", "Description")
System(alias, "Label", "Description")
System_Ext(alias, "Label", "Description")
SystemDb(alias, "Label", "Description")
SystemQueue(alias, "Label", "Description")
```

Containers:

```
Container(alias, "Label", "Technology", "Description")
Container_Ext(alias, "Label", "Technology", "Description")
ContainerDb(alias, "Label", "Technology", "Description")
ContainerQueue(alias, "Label", "Technology", "Description")
```

Components:

```
Component(alias, "Label", "Technology", "Description")
Component_Ext(alias, "Label", "Technology", "Description")
ComponentDb(alias, "Label", "Technology", "Description")
```

Boundaries:

```
Enterprise_Boundary(alias, "Label") { ... }
System_Boundary(alias, "Label") { ... }
Container_Boundary(alias, "Label") { ... }
Boundary(alias, "Label", "type") { ... }
```

Relationships (prefer unidirectional Rel):

```
Rel(from, to, "Label")
Rel(from, to, "Label", "Technology")
Rel_U / Rel_D / Rel_L / Rel_R(from, to, "Label")
```

Deployment:

```
Deployment_Node(alias, "Label", "Type", "Description") { ... }
Node(alias, "Label", "Type", "Description") { ... }
```

Layout:

```
UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
UpdateRelStyle(from, to, $textColor="blue", $offsetY="-30")
```

Full syntax lives in references/c4-syntax.md.

## Best Practices

1. Every element needs name, type, technology (where applicable), and description.
2. Use unidirectional arrows. Bidirectional Rel creates ambiguity.
3. Label arrows with action verbs — "Sends email using", "Reads from" — not just "uses".
4. Include technology labels on relationships — JSON/HTTPS, JDBC, gRPC, Avro.
5. Stay under 20 elements per diagram. Split by bounded context if needed.
6. Start at Level 1. One diagram per file. Meaningful aliases (`orderService`, not `s1`).
7. Keep descriptions under ~50 characters. Always include a specific title.
8. Containers are deployable units. Components live inside a container and are not independently deployed.
9. Model external systems as black boxes (`System_Ext`). Do not invent their internals.
10. For event-driven systems, show individual topics/queues — not a single "Kafka" box.

## Microservices Rules of Thumb

- Single team owns all services → model each service as a **Container** inside one system boundary.
- Separate teams own services → promote each service to a **System** on the context diagram; each team owns its own container diagram.
- Shared libraries are not containers. Omit them or show a bundled copy inside each consuming component.

See references/advanced-patterns.md for microservices, CQRS, API gateway, AWS, Kubernetes, and multi-region examples.

## Markdown File Shape

Each output file should contain:

1. Heading with system name and C4 level
2. One-sentence purpose and intended audience
3. A single `mermaid` fence with one diagram
4. Short notes on assumptions, out-of-scope items, and next diagrams to draw

## References

- references/c4-syntax.md — complete Mermaid C4 syntax
- references/common-mistakes.md — anti-patterns and pre-delivery checklist
- references/advanced-patterns.md — microservices, events, deployment, APIs

External:

- https://c4model.com/
- https://mermaid.js.org/syntax/c4.html
