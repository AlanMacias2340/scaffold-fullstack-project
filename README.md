# Scaffold Full-Stack Project

A portable Agent Skill for generating or adapting project folder structures with clear backend, frontend, and data areas.

The skill uses the CEDI project as a reference: ASP.NET Core backend folders, a feature-organized React frontend, a separate data area for seed/demo files, and optional docs and deployment folders. It tells the agent to inspect each target repository and adapt the layout instead of copying unused folders.

## Contents

- SKILL.md — the portable skill instructions
- docs/INSTALLATION.md — project-local and user-wide installation for Codex, Claude Code, OpenCode, and Cursor

## Install

See the [Installation Guide](docs/INSTALLATION.md).

## Use

After installation, ask your coding agent to use scaffold-fullstack-project and describe the project root and stack. The agent can then propose or create the requested folder structure. The package contains instructions only; it has no scripts or runtime dependencies.
