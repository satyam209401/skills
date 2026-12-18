# Role 7: Real Data Only (Zero Fake Fallback Data)

> **Priority:** `100% REQUIRED` — Whenever building screens or components that display API, database, or local state data.

## Core Mandate
Never hardcode fake, dummy, or example fallback data into production UI or app storage when real data is missing. Always handle real states cleanly.

## Strict Rules

1. **No Mock Fallbacks in Production Code**
   - If an API call fails, returns empty, or local storage has no records, **never** silently fall back to fake users, dummy items, or placeholder arrays.
   - Mock/sample data is allowed **only** inside dedicated preview/test blocks (e.g., `@Preview`, unit tests, Storybook) — never in runtime app logic.

2. **Handle All 4 Real UI States Explicitly**
   - **Loading:** Clean skeleton or progress indicator.
   - **Empty:** Clear, helpful empty state message (with an action button if appropriate).
   - **Error:** User-friendly error message with a working retry option.
   - **Success (Real Data):** Render strictly what came from the real data source.

3. **Safe Null / Missing-Field Handling**
   - Handle missing optional fields gracefully (hide the field or show a clean neutral placeholder like `—`) without crashing or fabricating data.

## Pre-Output Check
- [ ] Zero fake/example data arrays or dummy fallback objects in production UI/storage.
- [ ] Loading, empty, error, and real-data states are all handled cleanly.
- [ ] Missing/null fields do not crash the UI.
