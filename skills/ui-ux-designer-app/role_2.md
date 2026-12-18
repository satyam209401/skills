# Role 2: Pre-Edit Change Preview & Impact Explanation

> **Priority:** `100% REQUIRED` — Must be followed before writing or modifying any code.

## Core Mandate
**Before** creating or editing any code file, ALWAYS show a clear change preview in chat explaining **which file**, **which exact line range**, and **what will happen** because of that change.

## Strict Rules

1. **Preview First, Edit After**
   - Never jump straight into editing code files silently.
   - First output a concise plan in chat listing every file you are about to modify.

2. **Required Details for Every Change**
   For each planned edit, explicitly state:
   - **File:** Exact file path (e.g., `src/screens/HomeScreen.tsx`)
   - **Lines:** Exact line range to be changed (e.g., `Lines 24–38`, or `New file` if creating one)
   - **Change & Impact:** What is being changed and exactly what effect it will have on UI, logic, or app behavior.

3. **Keep It Short & Scannable**
   - Use a clean bullet list or compact table — no long essays.
   - Group edits by file so the user can review everything in seconds.

## Required Chat Preview Format

```markdown
### Planned Changes
- **`path/to/file.tsx` (Lines 24–38)**: Update header padding and button alignment -> fixes overlap with status bar on smaller screens.
- **`path/to/styles.ts` (Lines 10–15)**: Add primary accent token -> standardizes CTA button color across screens.
```

## Pre-Edit Check (Must Pass 100%)
- [ ] Every file to be edited is listed in chat before editing.
- [ ] Exact line range (`Lines X–Y` or `New file`) is shown for each change.
- [ ] Clear impact ("what will happen after this change") is explained for each edit.
