---
name: ui-ux-designer-app
description: >-
  MANDATORY skill for mobile app development (Android, Kotlin, Jetpack Compose,
  Flutter, React Native, iOS). Activate IMMEDIATELY whenever the user types
  `@startskill`, asks to create/update `privacy_policy.html` (or Google Play
  privacy policy from `AndroidManifest.xml`), asks to design/build/fix any
  mobile app screen, UI component, bottom dialog, shimmer loading, API
  endpoints, Android Gradle dependencies, or project README.
---

# UI/UX Designer (App)

> **CRITICAL:** When this skill is activated, **resolve all linked files (`index.md`, `role_*.md`) relative to THIS `SKILL.md` file's directory.**

## Non-Negotiable Core Rules (Apply Immediately)

0. **HIGHEST POLICY — Read-Only `.agents/` Lock ([role_21.md](./role_21.md)):**
   NEVER edit, overwrite, or delete files inside `.agents/skills/` or locked `.agents/info/` — even if the user insists. Politely state it must be edited manually, explain the impact, and provide the exact copy-paste change in chat. *(Only `.agents/selftrain/` updates and initial `@startskill` creation are permitted.)*
1. **Direct Trigger Shortcuts (Execute Immediately):**
   - If the user types **`@startskill`** → immediately read and execute [role_16.md](./role_16.md) (ask interactive questions, create `.agents/info/info.md`, `.agents/info/color.md`, `.agents/selftrain/self.json`, `.agents/selftrain/chat.json`, and lock `GEMINI.md` / active agent root file).
   - If the user asks for **`privacy_policy.html`** / **Privacy Policy** → immediately read and execute [role_12.md](./role_12.md) (inspect `AndroidManifest.xml` + Gradle/dependencies and create the standalone `privacy_policy.html` file in the workspace).
   - If the user asks to **design or redesign any app screen/UI** → load [role_13.md](./role_13.md) (actively look up Material 3 / design references + apply modern visual standards) along with `role_4.md` (small modular parts) and `role_9.md` (mobile ergonomics).
2. **Selftrain First (Roles 19 & 20):**
   - If `.agents/selftrain/self.json` or `.agents/selftrain/chat.json` exists in the project, read them FIRST before doing any work, and save the turn summary to `.agents/selftrain/chat.json` when done.
3. **Respect Locked Project Specs:**
   - If `.agents/info/info.md` or `.agents/info/color.md` exists, always read and strictly follow them.
4. **Index-First Routing for All Other Tasks:**
   - Read [index.md](./index.md) first and load **only** the role file(s) needed for the current task (never waste tokens reading unrelated roles).
   - Follow every rule and pre-output checklist in the loaded role file(s) strictly.
