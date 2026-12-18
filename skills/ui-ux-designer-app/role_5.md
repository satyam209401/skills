# Role 5: Smooth 60–90 FPS Performance & Zero-Lag UI

> **Priority:** `HIGH` — Required for lists, feeds, animations, media, and interactive screens.

## Core Mandate
Build every mobile screen, list, and animation for **lag-free 60–90 FPS rendering** with minimal re-renders/recompositions and zero heavy work on the UI/main thread.

## Strict Rules

1. **Keep the Main/UI Thread Light**
   - Never run heavy parsing, sorting, filtering, image decoding, or synchronous I/O directly inside render/build methods.
   - Offload expensive work to background threads/isolates or memoize derived state cleanly.

2. **Optimize Lists & Feeds**
   - Always use virtualized/lazy lists (`LazyColumn`, `FlatList`/`FlashList`, `ListView.builder`, `RecyclerView`) with stable keys.
   - Avoid rendering huge unpaginated lists or nesting scrollable containers in the same direction.

3. **Minimize Unnecessary Re-renders / Recompositions**
   - Keep state scoped as close as possible to the UI part that actually needs it.
   - Avoid creating unstable inline objects/callbacks inside hot list items when it triggers full-list redraws.

4. **Smooth Media & Animations**
   - Use properly sized/cached images with placeholders instead of decoding full-resolution assets repeatedly.
   - Prefer GPU-friendly transforms (`translate`, `scale`, `opacity`) over layout-thrashing animations.

## Pre-Output Check
- [ ] Virtualized lists with stable keys used for dynamic collections.
- [ ] No heavy computation or I/O on the UI thread during render.
- [ ] State updates do not trigger unnecessary full-screen re-renders.
- [ ] Animations and media loading stay smooth without frame drops.
