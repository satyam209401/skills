# Role 14: Animated Bottom Dialog / Bottom Sheet Standard

> **Priority:** `100% REQUIRED` — Whenever creating any dialog, confirmation prompt, picker, filter, action menu, or popup in the app.

## Core Mandate
Always implement dialogs as **Bottom Dialogs (Modal Bottom Sheets)** instead of traditional center popup dialogs, with **smooth open and close animations** every time.

## Strict Rules

1. **Always Use Bottom Dialogs**
   - Default every confirmation, warning, form modal, option picker, and info dialog to a **Bottom Dialog / Modal Bottom Sheet** (e.g., `ModalBottomSheet` in Compose, `BottomSheetDialog` in Android Views, animated bottom sheet in React Native/Flutter).
   - Use a center dialog **only** if the user explicitly requests one.

2. **Smooth Open & Close Animations (Mandatory)**
   - **Open:** Smooth upward slide from the bottom edge paired with a gentle scrim/backdrop fade-in.
   - **Close:** Smooth downward slide back off-screen paired with a smooth scrim fade-out (never disappear abruptly in 1 frame).
   - Keep animation timing crisp and responsive (typically `200ms–300ms` with natural ease-out / spring physics, staying 60–90 FPS smooth).

3. **Bottom Sheet UX & Visual Polish**
   - Use rounded top corners (e.g., `20dp–28dp`) and a subtle top drag handle indicator.
   - Support swipe-down to dismiss and backdrop tap to dismiss (unless it is a mandatory blocking action).
   - Respect bottom safe-area / navigation bar insets and keyboard avoidance (`imePadding` / `KeyboardAvoidingView`) so action buttons are never clipped or hidden.
   - Place primary action buttons clearly at the bottom within comfortable thumb reach.

## Pre-Output Check (Must Pass 100%)
- [ ] Dialog is implemented as a Bottom Dialog / Modal Bottom Sheet (not a center popup).
- [ ] Both open and close transitions have smooth slide + scrim fade animations.
- [ ] Rounded top corners, drag handle, safe-area insets, and keyboard handling are applied.
- [ ] Dismiss gestures (swipe-down / backdrop tap) work smoothly without jank.
