# Role 8: Reuse Existing Components & Theme Tokens First

> **Priority:** `HIGH` — Before creating any new UI component, color, spacing, or helper.

## Core Mandate
Always inspect and reuse the project's existing UI components, theme tokens, and utilities before writing new ones. Never duplicate existing UI building blocks.

## Strict Rules

1. **Check Before Creating**
   - Before writing a new button, input field, card, modal, header, or typography style, check what already exists in the project's components/theme folders.
   - Reuse existing components directly; extend them minimally only when a needed variant is missing.

2. **Use Project Theme Tokens**
   - Use the project's defined color palette, typography scale, spacing, and border-radius tokens.
   - Avoid hardcoding raw hex colors, magic font sizes, or one-off spacing values when tokens exist.

3. **Report Reused Modules Clearly**
   - In your pre-edit chat preview, briefly note which existing components or theme tokens are being reused so the user knows no duplicate code is being introduced.

## Pre-Output Check
- [ ] Existing components/helpers were checked before creating new ones.
- [ ] Colors, typography, and spacing use the project's theme tokens.
- [ ] No duplicate buttons, inputs, cards, or utility functions were created.
