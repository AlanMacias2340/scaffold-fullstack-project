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

## React + Vite + TypeScript libraries

Use this section only when the user selects React, Vite, and TypeScript or the target frontend already uses them. For a client-rendered React frontend, start from Vite's maintained React + TypeScript template instead of hand-writing the build configuration:

    npm create vite@latest frontend -- --template react-ts

Use the package manager already chosen by the repository and keep its lockfile. Use compatible current package versions; do not copy fixed versions from this guide.

### Core frontend packages

- Runtime: react and react-dom.
- Build and development: vite and one React plugin, normally @vitejs/plugin-react. Use the SWC React plugin only if the project selects it; do not install both.
- Types and checking: typescript, @types/react, and @types/react-dom.

The generated frontend should include the configuration and entry files expected by the Vite template, such as package.json, index.html, vite.config.ts, TypeScript configuration, src/main.tsx, and src/App.tsx. Keep the feature/shared folders from the example structure only when the app needs them.

### Optional libraries

Add these only when the requested application needs their capability:

| Need | Library choice | Guidance |
| --- | --- | --- |
| URL-based pages in a client-side app | react-router | Add when the app has multiple navigable views and the chosen framework does not already provide routing. |
| Fetching and caching server data | @tanstack/react-query | Use for shared asynchronous server state, caching, invalidation, and refetching. Keep server data out of a second global store. |
| HTTP requests | Browser fetch by default; axios when justified | fetch needs no dependency. Add axios when the project needs an existing shared HTTP client convention or features such as configured instances and interceptors. |
| Shared client-only state | React state/context first; zustand when needed | Add Zustand only when state is genuinely shared across distant features. Do not duplicate TanStack Query's server-state cache in it. |
| Utility CSS and theme tokens | Tailwind CSS | Use when utility-based styling fits the project. Set it up using the current Vite guide, define shared design tokens, and compose responsive and interaction states with utilities. Keep an existing styling system when the project already has one. |
| Custom React animation | motion | Add for component transitions, gestures, scroll, or layout animation. Import from `motion/react`; use CSS transitions for simple effects that do not need an animation library. |
| Animated UI primitives | @animate-ui/react and motion | Use when requested animations should be added to existing Radix UI, Base UI, or React Aria based components. Check current compatibility; for shadcn/ui, preview the CLI changes and animate only selected primitives. |
| Editable React component foundation | shadcn/ui | Use when selected as the project's component system. It distributes editable component source into the repository; follow its current Vite setup and add only the components the app needs. |
| Animated React components and effects | Magic UI | Optional companion to shadcn/ui, built with React, TypeScript, Tailwind CSS, and Motion. Add requested components individually and check their dependencies. |
| Copy-in animated React components and backgrounds | React Bits | Use when the user wants a component from its catalog. Choose the TypeScript or JavaScript and CSS or Tailwind variant that matches the project; React Bits installs source code into the project, so inspect each component's dependencies and use the CLI only for a requested component. |
| Complex form state | react-hook-form | Add for forms with substantial field state or validation; keep simple forms lightweight. Pair with a schema validator only when useful. |
| Runtime schema validation | zod | Use for validating untrusted form data, API payloads, or configuration with TypeScript type inference. With React Hook Form, add @hookform/resolvers and use zodResolver. Client-side validation does not replace backend validation. |
| Frontend tests | vitest and @testing-library/react | Add when the user requests test setup or the repository already has a test convention. Keep these in development dependencies. |

If requirements include server rendering, static generation, or React Server Components, check whether a React framework fits better before choosing a Vite-only app. Honor an explicit user choice of Vite.

These component sources overlap. Select a base component approach from the user's request or the existing project, then add Animate UI, Magic UI, or React Bits only for requested components or effects. Do not install every option during a basic project scaffold.

### Frontend design and animation workflow

Treat styling, component foundations, and animation as separate layers. Start with the project's existing choices; add libraries only for a requested capability.

- **Tailwind CSS** styles layouts and states with utility classes. Set it up with the current Vite integration guide, establish shared theme tokens such as colors, typography, and radius, then reuse those tokens across pages and components.
- **shadcn/ui** provides editable component source inside the project. Initialize it for the selected Vite setup, add only the components needed with its CLI, and customize the local source to match the design. Use it as the component foundation when the project has no existing one or the user selects it.
- **Motion for React (`motion`)** handles custom transitions, gestures, scroll effects, and layout animation. Install it only when needed, import `motion` from `motion/react`, and add animation props to the specific elements that need motion. Prefer CSS transitions for simple hover or focus changes. For example:

  ```tsx
  import { motion } from "motion/react";

  export function AnimatedButton() {
    return (
      <motion.button
        initial={{ opacity: 0, y: 8 }}
        animate={{ opacity: 1, y: 0 }}
        whileHover={{ scale: 1.02 }}
      >
        Save
      </motion.button>
    );
  }
  ```

- **Animate UI** adds motion to primitives used by existing components, including shadcn/ui setups. Check the project's primitive library and current version compatibility, install using its current guide, then preview one selected change (for example, `pnpm dlx @animate-ui/cli@latest animate accordion --dry-run`) before applying it. Avoid bulk-swapping every primitive without a requirement.
- **Magic UI** provides ready-made animated React components and visual effects. Add the specific component through its shadcn registry, for example `pnpm dlx shadcn@latest add @magicui/globe`, then import and adapt the generated source to the project's theme.
- **React Bits** provides copy-in components for animation, backgrounds, and interaction. Choose the TypeScript or JavaScript and Tailwind or CSS variant that matches the project, install one requested component through its CLI or copy its source, and add the dependencies listed for that component. For example, its CLI registry command can add a TypeScript/Tailwind variant: `pnpm dlx shadcn@latest add @react-bits/SplitText-TS-TW`.

For a new frontend, configure styling and theme tokens first, choose one component foundation, and then add individual catalog components or custom Motion effects as needed. Review copied source, aliases, peer dependencies, and styling assumptions before using it. Keep keyboard focus and control behavior intact, and make sure nonessential movement respects the user's reduced-motion preference.

Use the official guides for setup details: [Vite](https://vite.dev/guide/), [React with TypeScript](https://react.dev/learn/typescript), [React Router](https://reactrouter.com/start/declarative/installation), [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview), [Zustand](https://zustand.docs.pmnd.rs/learn/getting-started/introduction.html), [React Hook Form](https://react-hook-form.com/get-started), [Zod](https://zod.dev/), [Tailwind CSS with Vite](https://tailwindcss.com/docs/installation/using-vite), [Tailwind theme variables](https://tailwindcss.com/docs/theme), [Motion for React](https://motion.dev/docs/react), [Motion installation](https://motion.dev/docs/react-installation), [Animate UI](https://animate-ui.com/docs), [Animate UI installation](https://animate-ui.com/docs/installation), [React Bits](https://reactbits.dev/), [React Bits installation](https://reactbits.dev/get-started/installation), [shadcn/ui](https://ui.shadcn.com/docs), [shadcn/ui Vite setup](https://ui.shadcn.com/docs/installation/vite), [Magic UI](https://magicui.design/), [Magic UI installation](https://magicui.design/docs/installation), [Vitest](https://vitest.dev/guide/), and [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/).

## Structure decisions

- Follow the selected framework's conventions for source roots, tests, configuration, and build files. Do not force src/ folders, feature directories, or a particular casing style on a stack that uses another convention.
- In this example, put route definitions in backend/src/api/routes/. Put separate request handlers in backend/src/api/controllers/ or backend/src/api/handlers/ when the framework uses that split; combine routes and handlers when that is the framework's convention.
- Keep API contracts and business logic with the backend. Keep UI components and screens with the frontend. Add a shared package only when multiple parts of the project genuinely need it.
- Choose a clear location for the database schema or migrations based on the stack. Keep seed/sample datasets distinct from schema and application code when a separate data area is requested.
- Add documentation, deployment, container, or development-support folders only when the project's requirements call for them.
- Use placeholders rather than real credentials in example configuration files.
