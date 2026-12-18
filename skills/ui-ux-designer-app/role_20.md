# Role 20: Persistent Chat Log & Pre-Task Selftrain Boot (`.agents/selftrain/chat.json`)

> **Priority:** `ALWAYS (100% Required)` — Runs **FIRST** before every task (read) and logs every conversation turn (write).

## Core Mandate
Always run the **`.agents/selftrain/` boot check FIRST** before doing any work, and save every conversation turn cleanly into **`.agents/selftrain/chat.json`** so project context, decisions, and history are never lost across sessions.

## Strict Rules

1. **`selftrain` Always Runs First (Before Any Work)**
   - At the start of every task, before editing code or making decisions:
     1. Read `.agents/selftrain/self.json` (learned priorities & patterns — [role_19.md](./role_19.md)).
     2. Read the latest entries from `.agents/selftrain/chat.json` to restore recent chat context and past decisions.

2. **Save Every Chat Turn to `.agents/selftrain/chat.json`**
   - If `.agents/selftrain/chat.json` does not exist yet, create it automatically.
   - Append a clean, structured entry for each conversation turn inside `messages`:
     ```json
     {
       "version": 1,
       "messages": [
         {
           "timestamp": "2026-12-18T18:35:00+05:30",
           "user": "Short summary of what the user asked",
           "assistant": "Short summary of the decision, answer, or change made",
           "files": ["path/to/edited/file.kt"]
         }
       ]
     }
     ```

3. **Keep `chat.json` Valid, Readable & Safe**
   - Always keep `.agents/selftrain/chat.json` strictly valid JSON.
   - Store concise, clear summaries (not giant raw file dumps) so reading `chat.json` stays fast and token-efficient.
   - **Never** log passwords, API keys, tokens, or sensitive credentials in `chat.json`.

## Pre-Output Check (Must Pass 100%)
- [ ] `.agents/selftrain/` (`self.json` + `chat.json`) was checked **first** before starting the task.
- [ ] Current chat turn was appended cleanly to `.agents/selftrain/chat.json`.
- [ ] `.agents/selftrain/chat.json` remains valid JSON with zero secrets logged.
