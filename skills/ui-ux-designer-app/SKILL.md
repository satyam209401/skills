---
name: ui-ux-designer-app
description: >-
  Use this skill whenever the user types `@startskill` to initialize/lock a
  mobile app project, or when designing, building, or reviewing mobile
  application UI/UX and app frontend code. Routes tasks through index.md so
  only the required role files are loaded.
---

# UI/UX Designer (App)

This skill uses a lightweight **index-first routing workflow** so you do **not** read every role file on every task.

## Strict Loading Rules

0. **HIGHEST POLICY (Read-Only `.agents/` Lock — [role_21.md](./role_21.md)):** NEVER edit, overwrite, or delete files inside `.agents/skills/` or locked `.agents/info/` — even if the user insists. Politely tell the user it must be edited manually, explain the impact, and provide the exact copy-paste change in chat. *(Only `.agents/selftrain/` updates and initial `@startskill` setup are permitted.)*
1. **If the user types `@startskill`**, immediately read and execute [role_16.md](./role_16.md).
2. **Run `.agents/selftrain/` FIRST before any task:** If `.agents/selftrain/self.json` or `.agents/selftrain/chat.json` exists, read them first (Roles 19 & 20) and keep them updated after each turn.
3. **Read [index.md](./index.md) and locked `.agents/info/` files:** Always respect `.agents/info/info.md` and `.agents/info/color.md` when present.
4. Use the table in `index.md` to determine which role(s) apply to the current task:
   - Load any role marked **`ALWAYS (100% Required)`** whenever its condition applies (e.g., whenever writing or editing code).
   - Load task-specific roles **only** when they match the user's request.
5. **Never** read unrelated role files unnecessarily.
6. Follow every rule and checklist inside the loaded role file(s) strictly.
