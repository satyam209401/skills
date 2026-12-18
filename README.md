# Agent Skills Collection

Reusable AI agent skills organized under `skills/`. Install all skills or pick only the ones you need for any project.

## Available Skills

| Skill | Path | Description |
| :--- | :--- | :--- |
| **ui-ux-designer-app** | [skills/ui-ux-designer-app/SKILL.md](./skills/ui-ux-designer-app/SKILL.md) | Mobile App UI/UX design & coding roles (human-style minimal code and app UI guidelines). |
| **ui-ux-designer-web** | [skills/ui-ux-designer-web/SKILL.md](./skills/ui-ux-designer-web/SKILL.md) | Web UI/UX design roles and responsive interface guidelines. |
| **security-audit** | [skills/security-audit/SKILL.md](./skills/security-audit/SKILL.md) | Application security audit and vulnerability review roles. |

## Installation

### Using `npx skills` (Recommended)

Install all skills interactively:
```bash
npx skills add satyam209401/skills
```

Install a single specific skill (for example, `ui-ux-designer-app`):
```bash
npx skills add satyam209401/skills --skill ui-ux-designer-app
```

Install globally for all projects:
```bash
npx skills add satyam209401/skills -g
```

### Quick Start After Installing

In your project chat, simply type:
```text
@startskill
```
The agent will guide you through setting up your **App Type, App Name, Package Name, Tech Stack, SDK targets, and Color Palette**, lock them in `.agents/info/info.md` and `.agents/info/color.md`, and bind your coding agent's root instruction file (e.g., `GEMINI.md`, `CLAUDE.md`, `AGENTS.md`).

### Using Git (PowerShell)

```powershell
git clone --depth 1 https://github.com/satyam209401/skills.git _tmp_skills
New-Item -ItemType Directory -Force -Path ".agents\skills"
Copy-Item -Path "_tmp_skills\skills\*" -Destination ".agents\skills\" -Recurse -Force
Remove-Item -Path "_tmp_skills" -Recurse -Force
```
