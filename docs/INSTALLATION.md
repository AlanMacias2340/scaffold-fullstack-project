# Install the Skill

This repository contains a portable SKILL.md. Install it into a project-level skill directory to share it with that project, or into a user-level directory to make it available across projects.

The examples below use a POSIX shell (macOS, Linux, or WSL).

## 1. Get the skill source

Clone the repository once to a local directory:

    git clone --depth 1 https://github.com/AlanMacias2340/scaffold-fullstack-project.git "$HOME/.local/share/scaffold-fullstack-project"

The source file is:

    $HOME/.local/share/scaffold-fullstack-project/SKILL.md

## 2. Install in a project

Run the matching commands from the root of the project where you want the skill available.

### Codex

Project-level skill:

    mkdir -p .agents/skills/scaffold-fullstack-project
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" .agents/skills/scaffold-fullstack-project/SKILL.md

For all projects for your user, use:

    mkdir -p "$HOME/.agents/skills/scaffold-fullstack-project"
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" "$HOME/.agents/skills/scaffold-fullstack-project/SKILL.md"

Start a new Codex session or ask Codex to use the scaffold-fullstack-project skill explicitly.

### Claude Code

Project-level skill:

    mkdir -p .claude/skills/scaffold-fullstack-project
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" .claude/skills/scaffold-fullstack-project/SKILL.md

For all projects for your user, use:

    mkdir -p "$HOME/.claude/skills/scaffold-fullstack-project"
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" "$HOME/.claude/skills/scaffold-fullstack-project/SKILL.md"

Start a new Claude Code session, then invoke it with /scaffold-fullstack-project or let Claude select it when relevant.

### OpenCode

Project-level native skill directory:

    mkdir -p .opencode/skills/scaffold-fullstack-project
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" .opencode/skills/scaffold-fullstack-project/SKILL.md

For all projects for your user, use:

    mkdir -p "$HOME/.config/opencode/skills/scaffold-fullstack-project"
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" "$HOME/.config/opencode/skills/scaffold-fullstack-project/SKILL.md"

OpenCode also discovers compatible project skills in .agents/skills/ and .claude/skills/. In a prompt, you can call the skill with @scaffold-fullstack-project.

### Cursor

Project-level native skill directory:

    mkdir -p .cursor/skills/scaffold-fullstack-project
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" .cursor/skills/scaffold-fullstack-project/SKILL.md

For all projects for your user, use:

    mkdir -p "$HOME/.cursor/skills/scaffold-fullstack-project"
    cp "$HOME/.local/share/scaffold-fullstack-project/SKILL.md" "$HOME/.cursor/skills/scaffold-fullstack-project/SKILL.md"

Cursor also discovers .agents/skills/ project skills. In Agent chat, invoke it from the slash menu as /scaffold-fullstack-project, or describe the task and allow automatic selection.

## Updating or removing it

To update the local source checkout:

    git -C "$HOME/.local/share/scaffold-fullstack-project" pull --ff-only

Then repeat the copy command for each project or user-level install you want to update. Project-level installations can be committed so teammates receive the skill with the repository.

To remove an installation, delete its scaffold-fullstack-project folder from the selected skills directory.

If supporting files are added to this skill in a future version, copy the entire skill folder rather than only SKILL.md.

## Official references

- [Codex skill installation](https://developers.openai.com/api/reference/cli)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [OpenCode skills](https://opencode.ai/docs/skills)
- [Cursor Agent Skills](https://cursor.com/docs/skills)
