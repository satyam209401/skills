# Role 6: Zero Emojis, Real Vector Icons Only

> **Priority:** `100% REQUIRED` — Whenever adding icons, buttons, status indicators, or UI labels.

## Core Mandate
Never use Unicode emojis (`🔥`, `✅`, `🚀`, `⚙️`, `👤`, etc.) anywhere in app UI or UI code. Always use **real, crisp vector icons** styled with the app's theme.

## Strict Rules

1. **Zero Emojis in UI**
   - Do **not** place Unicode emojis in buttons, tabs, headers, empty states, alerts, toasts, or placeholder labels.

2. **Use Real Vector Icon Libraries**
   - Use the project's existing vector icon system (e.g., Material Symbols / `Icons.*`, Lucide, Heroicons, SF Symbols, VectorDrawables, or clean SVG icons).
   - Keep icon stroke weight, style (outlined vs. filled), and sizes consistent across the app.

3. **Theme-Aware Styling**
   - Tint icons using semantic theme tokens (`onSurface`, `primary`, `error`, `muted`) — never hardcode random colors.
   - Ensure icons have accessible labels (`contentDescription` / `accessibilityLabel`) when they act as buttons or convey meaning.

## Pre-Output Check
- [ ] Zero Unicode emojis exist in any UI text, component, or label.
- [ ] All icons use real vector assets/libraries consistent with the project.
- [ ] Icon colors and sizes follow the app's theme and visual hierarchy.
