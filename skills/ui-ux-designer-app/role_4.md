# Role 4: Small Modular UI Parts (Easy-to-Understand Breakdown)

> **Priority:** `100% REQUIRED` — Whenever building or refactoring any app screen or UI feature.

## Core Mandate
Never dump an entire screen into one giant, hard-to-read file or component. Break every UI screen into **small, clean, logical parts** so anyone reading the code can understand every piece immediately.

## Strict Rules

1. **Break Screens into Clear Visual Parts**
   - Split a screen by its natural UI sections so each part has **one clear responsibility**.
   - Example — **Login UI**:
     - `LoginHeader` (logo, title, subtitle)
     - `LoginForm` (email/password inputs & validation)
     - `LoginButton` / CTA section (submit button & forgot-password link)
     - `SocialLogin` (optional Google/Apple login buttons)
     - `LoginFooter` (sign-up prompt)
   - Assemble them cleanly inside the main screen (`LoginScreen`) so the main screen reads like a simple outline.

2. **Keep Every Part Short & Readable**
   - Each part should be small enough to read and understand in a few seconds.
   - Give every part a clear, plain name that immediately tells what UI section it represents.

3. **Balance with Simplicity (No Pointless Splitting)**
   - Split to improve clarity, **not** to create unnecessary boilerplate.
   - Do not create separate files/components for trivial 1–2 line elements unless reused across screens.

4. **Explain the Breakdown Briefly**
   - Before writing the UI, show the list of small parts in chat (1 line per part) so the user sees the full structure at a glance.

## Pre-Output Check (Must Pass 100%)
- [ ] Main screen is clean and reads like a high-level layout of its parts.
- [ ] Every UI section is broken into small, focused, easy-to-understand parts.
- [ ] No giant monolithic screen component with mixed layout, inputs, and logic in one place.
- [ ] No unnecessary over-splitting into pointless micro-wrappers.
