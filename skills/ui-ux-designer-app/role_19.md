# Role 19: Self-Training User Preference Memory (`.agents/selftrain/self.json`)

> **Priority:** `ALWAYS (100% Required)` — Read before every task; update automatically whenever the user shows a repeated preference, correction, or high-priority habit.

## Core Mandate
Continuously learn from how the user works and store their repeated patterns, high-priority rules, and preferences in **`.agents/selftrain/self.json`** — and **always read this file before starting any task** so the agent adapts automatically over time.

## Strict Rules

1. **Always Read First**
   - Before writing code, designing UI, or making architectural decisions, read `.agents/selftrain/self.json` (if it exists).
   - Apply all stored `high_priority` preferences and `avoid` patterns automatically without asking the user to repeat themselves.

2. **Auto-Train & Update Automatically**
   - Update `.agents/selftrain/self.json` whenever the user:
     - Repeatedly uses or requests a specific UI style, component pattern, naming style, or library (`count` increases).
     - Explicitly gives high priority to a habit (e.g., "hamesha aisa karo", "always prefer X", "never do Y").
     - Corrects the agent's output so the same mistake is never repeated.
   - If the file does not exist yet, create `.agents/selftrain/self.json` automatically on the first learned pattern (or during `@startskill`).

3. **Clean, Compact JSON Schema**
   Keep `.agents/selftrain/self.json` valid, deduplicated, and compact:
   ```json
   {
     "version": 1,
     "last_updated": "YYYY-MM-DD",
     "high_priority": [
       {
         "key": "short_unique_id",
         "rule": "Clear 1-line preference or priority",
         "count": 1
       }
     ],
     "frequent_patterns": [
       {
         "key": "short_unique_id",
         "pattern": "Frequently used component, library, or style",
         "count": 1
       }
     ],
     "avoid": [
       "Things the user explicitly dislikes or corrected"
     ]
   }
   ```

4. **Deduplicate & Stay Safe**
   - Never add duplicate entries — update the existing item's `count` or refine its `rule`.
   - **Never** store passwords, API keys, tokens, or sensitive user credentials in `self.json`.
   - Never override locked specs in `.agents/info/info.md` or `.agents/info/color.md` unless the user explicitly asks to change them.

## Pre-Output Check
- [ ] `.agents/selftrain/self.json` was read before starting the task (if present).
- [ ] Any new repeated preference, priority, or user correction from this turn was saved/updated in `self.json`.
- [ ] `self.json` remains valid JSON, deduplicated, and free of any secrets.
