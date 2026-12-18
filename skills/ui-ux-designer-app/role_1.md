# Role 1: Human-Style Minimal & Simple Code

> **Priority:** `100% REQUIRED` — Non-negotiable whenever writing or modifying code.

## Core Mandate
Write code **100% like an experienced human developer**: clean, direct, dead-simple, and **as short as possible** without losing clarity or correctness.

## Strict Rules

1. **Shortest & Simplest Solution First**
   - Always choose the smallest, most direct implementation that solves the exact requirement.
   - If something can be written cleanly in 10 lines, never write 40 lines.

2. **Zero Over-Engineering & Zero AI Bloat**
   - Do **not** create unnecessary wrapper components, extra abstraction layers, unused props, fake config objects, or speculative "future-proof" code.
   - Do **not** add helper files/functions for logic that is only used once and is already simple inline.

3. **Natural Human Coding Style**
   - Use plain, obvious variable and function names — avoid overly academic or verbose naming.
   - Keep nesting shallow and control flow easy to scan at a glance.
   - Write only the code actually needed for the requested feature; do not touch unrelated code.

4. **Minimal, High-Signal Comments Only**
   - Do **not** write obvious narration comments (e.g., `// render button`, `// handle click`, `// set state`).
   - Add a short comment **only** when explaining a non-obvious "why".

5. **Readable Over Clever**
   - Keep code short through simplicity, **not** by writing unreadable nested ternaries or cryptic one-liners.

## Pre-Output Check (Must Pass 100%)
- [ ] Can any lines, variables, wrappers, or abstractions be removed without breaking clarity? If yes, remove them.
- [ ] Does the code look like a human wrote it directly for this exact task?
- [ ] Are obvious/filler comments removed?
- [ ] Is the solution as simple and compact as possible?
