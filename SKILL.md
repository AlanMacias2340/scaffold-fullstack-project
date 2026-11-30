---
name: scaffold-fullstack-project
description: Generate or adapt a full-stack project folder structure with separate backend, frontend, and data areas. Use for project scaffolding or folder organization, adapting to the target repository's stack and conventions.
---

# Scaffold Full-Stack Project

Create a clear project layout for the requested application. When working in this repository, use the CEDI layout below as a reference. For another repository, inspect its stack and conventions first; do not copy CEDI-specific choices without a reason.

## Workflow

1. Inspect the target directory before changing it. Read applicable `AGENTS.md` files, the README, dependency manifests, and existing compose or deployment files. Identify whether the user wants a new project folder, an explanation of a proposed tree, or additions to the current project.
2. Keep the user's requested root path and names. Preserve existing files and conventions. If the project already has a backend, frontend, or data directory, extend its current organization instead of creating a competing duplicate.
3. Propose or create only the parts requested and useful for the selected stack. Do not add empty generic folders, starter code, dependencies, or configuration files just to fill out a template. Use `.gitkeep` only when an otherwise empty directory must be tracked by Git.
4. Keep application schema definitions, seed/demo data, and instructions in distinct places. Never create real credentials or copy local secrets into generated files; use an example environment file with placeholder values when requested.
5. After creating a layout, list the resulting paths and briefly explain the purpose of the main areas. If the user asked only for a proposal, return the tree without modifying files.

## CEDI reference layout

This repository uses a root-level monorepo. A compact version of its layout is:

```text
project/
├── backend/
│   ├── Api/                 # API contracts and shared API helpers
│   ├── Database/            # PostgreSQL connections, canonical schema, initialization
│   ├── Routes/              # HTTP endpoint mappings
│   ├── Services/            # Domain and integration logic
│   ├── Program.cs           # Application setup and dependency registration
│   └── <application>.csproj
├── frontend/
│   ├── public/
│   └── src/
│       ├── api/             # Shared API client
│       ├── components/      # Reusable UI
│       ├── contexts/
│       ├── features/<name>/ # Feature-first screens and feature components
│       ├── hooks/
│       ├── layouts/
│       ├── query/
│       ├── routes/
│       ├── services/
│       ├── stores/
│       ├── styles/
│       └── types/
├── data/                    # Seed, demo, or import data
├── docs/
│   └── data/                # Data setup and loading instructions
├── deploy/                  # Deployment-specific configuration, when needed
├── dev/                     # Local development tools, when needed
├── compose.yaml             # Local service orchestration, when used
├── compose.dev.yaml         # Development overrides, when useful
└── .env.example             # Placeholder configuration, never real secrets
```

In this project, the backend is an ASP.NET Core .NET 8 minimal API. Endpoint mapping is grouped under `Routes/`, domain and integration logic under `Services/`, and database setup under `Database/`. PostgreSQL's canonical schema is `backend/Database/schema.sql`; it is embedded as a fresh-database baseline, and the initializer checks existing databases rather than applying schema migrations. Optional demo or seed SQL is in root `data/`, with loading instructions under `docs/data/`. MongoDB is an auxiliary store, not a replacement for the PostgreSQL schema.

The frontend is React with TypeScript and Vite. It separates shared code by responsibility and keeps application-specific screens under `src/features/<feature>/`. Keep that feature-first pattern when adding frontend areas here; create nested feature component folders only when they are needed.

Compose, environment examples, Nginx configuration, and development utilities are optional root-level concerns. Include them when the target project uses those tools; do not assume every scaffold needs them.

## Adaptation rules

- Treat this tree as a reference, not a fixed template. For a different stack, use its existing source, test, and configuration conventions.
- Choose one clear owner for each concern: backend API and business logic, frontend UI, database schema or migrations, and import/seed data.
- Put database schema or migrations with backend/database code when that is the repository's convention; keep reusable or demo data in a separate `data/` area when requested.
- Group backend endpoints and services in ways consistent with the framework. In CEDI, route mapping files are organized by endpoint area and platform-specific Android routes are nested under `Routes/routes_android/`.
- Avoid creating test, scripts, shared-library, or deployment directories unless the project needs them or the user asks for them.
