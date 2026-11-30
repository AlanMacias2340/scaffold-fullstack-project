# Scaffold Full-Stack Project

A portable Agent Skill for generating or adapting full-stack project folder structures with separate backend, frontend, and data areas.

The skill is stack-neutral. It includes a detailed example project tree for backend, frontend, data, tests, and supporting areas, plus guidance on the core and optional libraries for React + Vite + TypeScript projects, including shadcn/ui as an optional component foundation and Magic UI, Animate UI, and React Bits as optional component sources. Agents should adapt the examples to the target project's conventions rather than copy every folder or dependency.

## Contents

- SKILL.md — the skill instructions
- docs/INSTALLATION.md — project-level and user-wide installation for Codex, Claude Code, OpenCode, and Cursor

## Install

See the [Installation Guide](docs/INSTALLATION.md).

## Use

After installation, ask your coding agent to use scaffold-fullstack-project and describe the project root and stack. The agent can propose or create the requested folder structure. This package contains instructions only and has no runtime dependencies.
