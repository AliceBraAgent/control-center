# BRABENDER Control Center

Central platform for managing company data and internal processes.

## Vision

A collaboration platform where humans and AI agents work side by side — managing customers, contracts, sales, products, and development workflows.

## Tech Stack

- **Frontend:** React + shadcn/ui + TypeScript
- **Backend:** .NET 8 (C#)
- **Infrastructure:** Docker / Docker Compose
- **Task Management:** GitHub Issues & Projects (migrating to built-in later)

## Repositories

| Repo | Purpose |
|------|---------|
| [control-center](https://github.com/AliceBraAgent/control-center) | Ideas, tasks, docs, spaces, project management (this repo) |
| [control-center-frontend](https://github.com/AliceBraAgent/control-center-frontend) | React + shadcn/ui + TypeScript |
| [control-center-backend](https://github.com/AliceBraAgent/control-center-backend) | .NET 8 Web API |

## Project Structure (this repo)

```
control-center/
├── docs/              # Architecture, concepts, decisions
├── spaces/            # Space definitions & templates
└── ideas/             # Idea proposals & refinements
```

## Spaces

Spaces are hierarchical, scoped contexts that define the boundaries of a project, epic, or domain. Each space carries its own memory, skills, and agent configuration. Spaces inherit from parent spaces and can relate to siblings.

## Getting Started

_Coming soon_

## License

Proprietary — BRABENDER
