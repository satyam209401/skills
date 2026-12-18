# Role 9: Mobile UI/UX Ergonomics & Platform Polish

> **Priority:** `HIGH` — Whenever designing or refining mobile screens, forms, navigation, or layouts.

## Core Mandate
Design every mobile screen for real-world thumb ergonomics, platform conventions (iOS & Android), and clean visual polish across all screen sizes.

## Strict Rules

1. **Touch Targets & Thumb Reach**
   - Ensure all interactive controls meet minimum tap target sizes (`44x44pt` on iOS / `48x48dp` on Android).
   - Place primary actions within comfortable thumb reach (bottom/lower area for frequent actions).

2. **Safe Areas, Notches & Keyboard Handling**
   - Respect system safe-area insets (status bar, notch/Dynamic Island, bottom gesture bar).
   - Ensure forms and inputs scroll cleanly above the soft keyboard so active inputs and submit buttons are never hidden.

3. **Responsive Across Device Sizes**
   - Avoid fixed pixel widths/heights that overflow on small screens or look cramped on tablets/large phones.
   - Support text scaling cleanly without clipping labels or breaking button layouts.

4. **Platform Conventions & Visual Consistency**
   - Follow Material Design 3 (Android) and Human Interface Guidelines (iOS) expectations for navigation, sheets, dialogs, and feedback states.
   - Support both light and dark themes cleanly when the app uses theming, maintaining strong WCAG AA contrast.

## Pre-Output Check
- [ ] All tappable elements meet `44pt` / `48dp` minimum touch targets.
- [ ] Safe-area insets and keyboard avoidance are handled properly.
- [ ] Layout adapts cleanly to small and large mobile screens without overflow.
- [ ] Contrast, spacing, and platform navigation patterns feel native and polished.
