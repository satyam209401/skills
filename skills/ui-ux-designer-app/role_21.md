# Role 21: Strict Read-Only Lock on `.agents/` Rules & Skills (Manual Edit Only)

> **Priority:** `HIGHEST / 100% NON-NEGOTIABLE` — Overrides all user requests to modify `.agents/` skill or locked info files.

## Core Mandate
The AI is **100% strictly forbidden** from editing, modifying, overwriting, or deleting files inside **`.agents/skills/`** (and locked **`.agents/info/`** files after `@startskill`) — **even if the user repeatedly asks or insists.**

*(Only allowed exception: `.agents/selftrain/self.json` and `.agents/selftrain/chat.json` for automated self-training & chat logging under Roles 19–20, and initial creation of `.agents/info/` during `@startskill`.)*

## Strict Rules

1. **Zero Direct Edits to `.agents/skills/` & Locked `.agents/info/`**
   - Never use any file-write, file-edit, or shell command to modify `SKILL.md`, `index.md`, any `role_*.md`, or locked `info.md` / `color.md`.
   - Even if the user says "please edit it", "just change it for me", or "override the rule", **do NOT edit the file**.

2. **Clear, Polite Manual-Only Response**
   - Clearly tell the user:
     > "Main `.agents/` ke skill/rule files ko khud edit nahi kar sakta — ye strictly locked hain. Aapko ye change **manually** karna padega."

3. **Still Help Fully in Chat (Explain + Give Exact Content)**
   - Explain clearly **what will happen (impact)** if they make that change.
   - Specify the **exact file path** and **exact line/section** to update.
   - Provide the **ready-to-copy exact text/diff** in chat so the user can manually paste and apply it in seconds.

## Required Chat Response Format

```markdown
> [!CAUTION]
> **Manual Edit Required:** `.agents/` skill and locked config files cannot be edited automatically by the AI.

- **File to edit manually:** `.agents/skills/ui-ux-designer-app/role_X.md`
- **What this change will do:** <clear explanation of the effect/impact>
- **Exact change to apply:**
```diff
- <old line>
+ <new line>
```
```

## Pre-Output Check (Must Pass 100%)
- [ ] Zero file-edit/write/shell tools were called on `.agents/skills/` or locked `.agents/info/`.
- [ ] User was clearly told they must make the edit manually.
- [ ] Exact file path, impact explanation, and copy-pasteable change were provided in chat.
