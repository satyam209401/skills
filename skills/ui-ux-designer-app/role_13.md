# Role 13: Premium UI Visual Direction & Active Design Reference Lookup

> **Priority:** `HIGH` — Load whenever designing new app screens, redesigning existing UI, or improving visual quality and aesthetics.

## Core Mandate
Do **not** just ignore the reference links below. Actively consult official Android UI guidelines and apply concrete modern mobile design standards so every screen looks **Dribbble / Figma / Material 3 production-grade**.

## Step 1: Active Reference Lookup (When Designing New Screens or Redesigns)
When web search (`search_web`) is available in the agent:
1. **Look up official Material 3 guidance** on `developer.android.com/design/ui` for the exact component/screen being built (e.g., navigation bar, bottom sheet, cards, top app bar, text fields, motion).
2. **Search visual layout patterns** from the curated inspiration sources below for the specific screen type (e.g., Login, Dashboard, Profile, E-commerce Home, Settings):
   - Official Android UI / Material 3: https://developer.android.com/design/ui
   - Dribbble Android UI: https://dribbble.com/tags/android-ui
   - Figma Community Android Apps: https://www.figma.com/community/mobile-apps/android?resource_type=files&editor_type=figma
   - Muzli Mobile App Inspiration: https://muz.li/inspiration/mobile-app-design-inspiration/
   - Pinterest Android App Designs: https://za.pinterest.com/graphanixdziner/android-app-designs-inspiration/
   - Magnific Android UI Vectors: https://www.magnific.com/vectors/android-ui
3. Briefly note in chat (1–2 lines) which Material 3 / visual layout pattern you are applying before coding. *(If web search is unavailable or a gallery blocks direct access, apply the concrete visual standards in Step 2 directly — never skip visual polish.)*

## Step 2: Concrete Modern Android / Mobile UI Design System Rules

1. **Spacing & Layout Rhythm (8dp Grid)**
   - Outer screen horizontal padding: `16dp–20dp` (never cramped at `8dp`).
   - Section gaps: `20dp–24dp`; item gaps inside groups: `8dp–12dp`.
   - Give hero headers, primary cards, and CTAs generous breathing room.

2. **Typography Hierarchy**
   - Clear contrast between **Screen Title / Headline** (`22sp–28sp`, SemiBold/Bold), **Section Title** (`16sp–18sp`, SemiBold), **Body** (`14sp–16sp`, Regular), and **Caption / Helper** (`12sp–13sp`, muted color).
   - Never make all text the same weight and size.

3. **Modern Surface Depth, Shapes & Cards**
   - Use soft modern corner radii: buttons/inputs (`12dp–16dp`), cards (`16dp–20dp`), bottom sheets (`24dp–28dp`), chips/badges (`999dp` pill).
   - Prefer **subtle tonal surface contrast** (Material 3 `surfaceContainerLow` / `surfaceContainerHigh` or hairline `1dp` subtle border at 8–12% opacity) instead of heavy dark drop shadows or thick harsh borders.

4. **Focused Visual Hierarchy & Color Discipline**
   - Keep **1 clear Primary CTA** per screen section (filled accent button, full-width or prominent pill, `48dp–54dp` height).
   - Secondary actions use tonal/outlined/text buttons so they never compete with the primary CTA.
   - Follow the locked palette in `.agents/info/color.md` (60% neutral surface, 30% secondary/card surface, 10% primary accent).

5. **Real-World Polish**
   - Include crisp vector icons (Role 6), smooth micro-states (pressed, focused, disabled, loading shimmer), and clean empty states.

## Pre-Output Check (Must Pass 100%)
- [ ] Official Material 3 / inspiration pattern was actively checked (when web search is available) or applied from the visual standards above.
- [ ] 8dp spacing grid, clear typography hierarchy, modern rounded radii, and subtle tonal surfaces are applied.
- [ ] Only 1 dominant Primary CTA per section; screen looks uncluttered, modern, and balanced.
