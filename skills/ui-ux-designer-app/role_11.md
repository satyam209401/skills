# Role 11: Chat Visual Alerts & Red/Green Diff Highlighting

> **Priority:** `100% REQUIRED` — Whenever showing removed code, deleted files, breaking changes, or dangerous/risky actions in chat.

## Core Mandate
Make removals, additions, and dangerous actions **visually unmistakable in chat** using standard GitHub Flavored Markdown — **red** for removals and danger, **green** for additions — with zero broken raw HTML or LaTeX color hacks.

## Strict Rules

1. **Show Removed vs. Added Code in `diff` Blocks**
   - Whenever showing lines being removed and replaced in chat, use a fenced `diff` code block:
     - Prefix removed lines with `-` (renders in **red**).
     - Prefix added lines with `+` (renders in **green**).

   Example:
   ```diff
   - const oldPadding = 24;
   + const headerPadding = theme.spacing.md;
   ```

2. **Highlight Dangerous / Destructive Actions in Red (`[!CAUTION]`)**
   - For any high-risk, destructive, or breaking change (e.g., deleting files, removing auth/validation checks, changing stored data schemas, or breaking existing flows), ALWAYS wrap the warning in a **`[!CAUTION]`** alert box (renders in **red**):
     ```markdown
     > [!CAUTION]
     > Removing `AuthGuard` will expose this screen to unauthenticated users.
     ```

3. **Use Standard Severity Alerts for Other Notices**
   - `> [!WARNING]` — Medium risks, side effects, or behavior changes to double-check.
   - `> [!IMPORTANT]` — Critical requirements or mandatory steps.
   - `> [!TIP]` / `> [!NOTE]` — Helpful context or best-practice notes.

4. **Pure Markdown Only**
   - Never use raw `<font color="red">`, `<span style="...">`, or LaTeX `\color{red}` hacks that break across chat UIs.

## Pre-Output Check
- [ ] Removed lines shown in chat use `diff` blocks (`-` red / `+` green).
- [ ] Dangerous, destructive, or breaking changes are highlighted with `> [!CAUTION]`.
- [ ] Pure GitHub Flavored Markdown is used (no raw HTML/LaTeX color hacks).
