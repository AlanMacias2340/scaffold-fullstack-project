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

## Example project structure

This is a fuller example of a backend/frontend/data project. It is a menu of common areas, not a required checklist. Include only the folders the application needs, and use the selected framework's conventions for naming and placement.

    project-root/
    ├── backend/
    │   ├── src/
    │   │   ├── api/
    │   │   │   ├── routes/             # route definitions and URL-to-handler mapping
    │   │   │   ├── controllers/         # optional request/response handlers
    │   │   │   ├── middleware/
    │   │   │   └── dto/                # API request and response shapes, when used
    │   │   ├── application/            # use cases and orchestration, when useful
    │   │   ├── config/                 # application configuration
    │   │   ├── domain/                 # domain models and rules, when useful
    │   │   ├── infrastructure/
    │   │   │   ├── persistence/        # database access and adapters, when used
    │   │   │   └── integrations/       # external service adapters, when used
    │   │   └── shared/                 # backend-only shared code, when needed
    │   ├── tests/
    │   │   ├── unit/
    │   │   └── integration/
    │   ├── Dockerfile                  # when containerized
    │   └── .env.example                # backend-specific placeholders, when needed
    ├── frontend/
    │   ├── public/                     # static files, when used
    │   ├── src/
    │   │   ├── api/                    # API client and request helpers
    │   │   ├── assets/
    │   │   ├── components/             # reusable UI
    │   │   ├── contexts/               # framework-specific shared providers, when used
    │   │   ├── features/
    │   │   │   └── <feature-name>/
    │   │   │       ├── components/
    │   │   │       ├── hooks/
    │   │   │       ├── pages/
    │   │   │       └── services/
    │   │   ├── hooks/
    │   │   ├── layouts/
    │   │   ├── routes/
    │   │   ├── services/
    │   │   ├── state/                  # stores, when the app needs them
    │   │   ├── styles/
    │   │   ├── types/
    │   │   └── utils/
    │   ├── tests/
    │   ├── Dockerfile                  # when containerized
    │   └── package.json                # only for JavaScript package managers
    ├── data/
    │   ├── seeds/                      # initial records for development or setup
    │   ├── fixtures/                   # sample data used by automated checks
    │   ├── imports/                    # source files loaded into the application
    │   └── exports/                    # generated or user-requested exports
    ├── docs/
    │   ├── architecture/
    │   ├── data/
    │   └── deployment/
    ├── deploy/                         # deployment manifests and proxy configuration
    ├── scripts/                        # repeatable project commands
    ├── compose.yaml                    # local service orchestration, when used
    ├── .env.example                    # placeholder settings, when needed
    ├── .gitignore
    └── README.md

Do not create every entry just because it appears here. For example, a small application may not need application/domain layers, frontend state storage, fixtures, imports/exports, scripts, Dockerfiles, or deployment files. Keep production schema and migrations with the backend/database convention; use data/ for datasets such as seeds, fixtures, imports, or exports.

## Structure decisions

- Follow the selected framework's conventions for source roots, tests, configuration, and build files. Do not force src/ folders, feature directories, or a particular casing style on a stack that uses another convention.
- In this example, put route definitions in backend/src/api/routes/. Put separate request handlers in backend/src/api/controllers/ or backend/src/api/handlers/ when the framework uses that split; combine routes and handlers when that is the framework's convention.
- Keep API contracts and business logic with the backend. Keep UI components and screens with the frontend. Add a shared package only when multiple parts of the project genuinely need it.
- Choose a clear location for the database schema or migrations based on the stack. Keep seed/sample datasets distinct from schema and application code when a separate data area is requested.
- Add documentation, deployment, container, or development-support folders only when the project's requirements call for them.
- Use placeholders rather than real credentials in example configuration files.
