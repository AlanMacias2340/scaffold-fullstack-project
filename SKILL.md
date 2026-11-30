---
name: scaffold-fullstack-project
description: Generate or adapt a full-stack project folder structure with separate backend, frontend, and data areas. Use for project scaffolding or folder organization, adapting to the target repository's stack and conventions.
---

# Scaffold Full-Stack Project

Generate a clear folder structure for the requested application. Keep the guidance stack-neutral: do not inherit the technologies, architecture, or file conventions of the repository where this skill is stored unless the user asks for them.

## Workflow

1. Inspect the target directory before changing it. Read applicable AGENTS.md files, the README, dependency manifests, and existing build, compose, or deployment files. Determine whether the user wants a new project folder, a proposed tree, or changes to an existing project.
2. Preserve the requested root path, names, and existing conventions. If backend, frontend, or data areas already exist, extend them instead of creating competing duplicates.
3. Identify the selected stack from the repository or the user's request. For an empty project with no stack choice, keep the structure framework-neutral. Ask for a stack only when needed to create framework-specific files or code.
4. Keep responsibilities clear:
   - backend/ contains server-side application code, APIs, and business logic.
   - frontend/ contains the user-facing client and its assets.
   - data/ contains requested seed, sample, import, or export data. Keep these separate from production database schema or migration files according to the chosen stack's conventions.
   - docs/, deploy/, scripts/, and similar areas are optional; include them only when useful or requested.
5. Create only the requested and useful directories or starter files. Do not overwrite existing files, add dependencies, or add empty generic folders to fill a template. Use .gitkeep only when an otherwise empty directory must be tracked by Git.
6. After creating the structure, list the resulting paths and briefly explain the main areas. If the user asked only for a proposal, return the tree without modifying files.

## Generic starting pattern

Use this as a starting point, not a required template. Omit optional folders that do not fit the project, and adapt the internal layout to the framework.

    project/
    ├── backend/
    │   ├── src/                    # when idiomatic for the selected backend
    │   └── tests/                  # when requested or already conventional
    ├── frontend/
    │   ├── public/                 # when the client serves static assets
    │   └── src/
    │       ├── components/         # shared UI, when appropriate
    │       └── features/           # feature-first organization, when appropriate
    ├── data/
    │   ├── seeds/                  # when the project needs seed data
    │   └── imports/                # when the project needs input datasets
    ├── docs/                       # optional project documentation
    ├── deploy/                     # optional deployment configuration
    ├── README.md
    └── .env.example                # only when configuration values are needed

## Structure decisions

- Follow the selected framework's conventions for source roots, tests, configuration, and build files. Do not force src/ folders, feature directories, or a particular casing style on a stack that uses another convention.
- Keep API contracts and business logic with the backend. Keep UI components and screens with the frontend. Add a shared package only when multiple parts of the project genuinely need it.
- Choose a clear location for the database schema or migrations based on the stack. Keep seed/sample datasets distinct from schema and application code when a separate data area is requested.
- Add documentation, deployment, container, or development-support folders only when the project's requirements call for them.
- Use placeholders rather than real credentials in example configuration files.
