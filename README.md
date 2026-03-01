# BRABENDER Control Center

Central platform for managing company data and internal processes.

## Vision

A collaboration platform where humans and AI agents work side by side — managing customers, contracts, sales, products, and development workflows.

## Tech Stack

- **Frontend:** React + shadcn/ui + TypeScript
- **Backend:** .NET 8 (C#)
- **Infrastructure:** Docker / Docker Compose
- **Task Management:** GitHub Issues & Projects (migrating to built-in later)

## Project Structure

```
control-center/
├── frontend/          # React + shadcn/ui application
├── backend/           # .NET Web API
├── docker/            # Dockerfiles & docker-compose
├── docs/              # Architecture, concepts, decisions
└── spaces/            # Space definitions & templates
```

## Spaces

Spaces are hierarchical, scoped contexts that define the boundaries of a project, epic, or domain. Each space carries its own memory, skills, and agent configuration. Spaces inherit from parent spaces and can relate to siblings.

## Getting Started

_Coming soon_

## License

Proprietary — BRABENDER
