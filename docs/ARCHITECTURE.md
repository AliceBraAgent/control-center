# Architecture

## Overview

The Control Center is a web application with a React frontend and .NET backend, running in containers.

## Data Domains

- **Customers** — company profiles, contacts, communication history
- **Contracts** — agreements, terms, SLAs, renewal dates
- **Sales** — pipeline, opportunities, forecasts
- **Products** — TMS, Driver Companion, Telematics — features, versions, roadmaps

## Process Domains

- **Sales Pipeline** — lead → opportunity → proposal → contract
- **Development Pipeline** — idea → requirement → epic → concept → tasks → execution → review
- **Project Management** — milestones, timelines, resource allocation

## Spaces Model

Spaces provide hierarchical context scoping:

```
BRABENDER (root)
├── Products/
│   ├── TMS/
│   ├── Driver Companion/
│   └── Telematics/
├── Clients/
│   ├── Client-A/  → relates to: Products/TMS
│   └── Client-B/
└── Internal/
    └── Control Center/
```

### Space Properties
- **Memory** — accumulated context, decisions, history
- **Skills** — domain-specific instructions and tooling
- **Agents** — assigned roles and configurations
- **Tasks** — work items scoped to this space
- **Inheritance** — child spaces inherit parent context
- **Relations** — cross-references to related spaces

## Agent Roles

| Role | Type | Responsibilities |
|------|------|-----------------|
| PM Agent | Persistent | Idea refinement, requirements, prioritization |
| Architect Agent | Persistent | Technical concepts, task breakdown, code review |
| Developer Agent | Per-task | Implementation via Claude Code |
| Alice (Manager) | Persistent | Orchestration, oversight, coordination |
