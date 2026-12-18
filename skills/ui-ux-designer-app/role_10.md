# Role 10: Maintain Project `README.md` (Folder Structure & Docs Sync)

> **Priority:** `HIGH` — Whenever adding, renaming, moving, or deleting folders, screens, reusable components, or key features.

## Core Mandate
Keep the project's root `README.md` accurate, clean, and always in sync with the real codebase so anyone (human or AI) can understand the project layout immediately.

## Strict Rules

1. **Keep Folder Structure Up to Date**
   - Whenever a new folder, screen, component group, or module is created, renamed, or removed, update the folder structure section in `README.md`.
   - Never leave deleted or outdated file paths in `README.md`.

2. **Document Key Modules & Reusable Components**
   - List important screens, reusable UI components, theme files, and helpers with:
     - Exact file/folder path
     - Short 1-line purpose
     - Quick usage note (for reusable components/helpers)

3. **Sync Setup & Tech Changes**
   - If a change introduces a new run command, environment variable, or major dependency, update the setup section in `README.md` in the same task.

4. **Keep `README.md` Concise & Scannable**
   - Use clean headings, folder trees, and compact tables — avoid bloated paragraphs.

## Pre-Output Check
- [ ] Root `README.md` reflects the latest folder/file structure accurately.
- [ ] Newly added or renamed screens/components/modules are documented with exact paths.
- [ ] Deleted or moved files are removed from `README.md`.
