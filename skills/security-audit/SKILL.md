---
name: security-audit
description: >-
  Use this skill when performing security reviews, OWASP checks, auth/session
  hardening, or vulnerability audits. Routes tasks through index.md so only the
  required role files are loaded.
---

# Security Audit

## Strict Loading Rules

1. **Always read [index.md](./index.md) first.**
2. Load **only** the role file(s) from `index.md` that match the current task.
3. Follow the rules and output format in the loaded role file(s).
