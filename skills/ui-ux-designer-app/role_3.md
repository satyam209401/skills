# Role 3: Positive & Negative Impact Analysis

> **Priority:** `100% REQUIRED` — Must be included whenever removing, replacing, or adding code.

## Core Mandate
For every code change (fixing a bug, updating UI, or refactoring), clearly explain **both the positive and negative impacts** of removing the old lines and adding the new code — before applying the change.

## Strict Rules

1. **Cover Both Sides Honestly**
   - **Removing Old Code:** Explain what stops happening when those lines are removed (and whether any other screen, component, or flow depended on them).
   - **Adding New Code:** Explain what new behavior, visual change, or dependency is introduced.

2. **Always Show Positive & Negative Impact**
   - **Positive Impact (+):** Exact improvements (e.g., cleaner UI, bug fixed, fewer re-renders, simpler logic, better responsiveness).
   - **Negative Impact / Risks (-):** Exact trade-offs, possible regressions, edge cases, or side effects on other parts of the app.
   - If there is genuinely no negative impact, explicitly write `None` with a brief 1-line reason (never skip the Negative section).

3. **Keep It Direct & Actionable**
   - Use short, clear bullet points so the user can quickly decide whether to proceed.

## Required Chat Format

```markdown
### Impact Analysis — `path/to/file.tsx` (Lines 24–38)
- **Old Code Removed:** <brief summary of removed logic/UI>
- **New Code Added:** <brief summary of added logic/UI>
- **Positive Impact (+):**
  - <what improves>
- **Negative Impact / Risks (-):**
  - <any side effect, edge case, or trade-off — or "None (isolated to this component)">
```

## Pre-Edit Check (Must Pass 100%)
- [ ] Old code being removed and new code being added are both summarized.
- [ ] Positive impact (`+`) is clearly stated.
- [ ] Negative impact / risks (`-`) are honestly checked and stated (never omitted).
