# Role 22: Ultra-Fast App UX, Shimmer Loading & Lightweight Assets (SVG/WebP)

> **Priority:** `HIGH` — Load whenever building loading states, media/images, feeds, icons/illustrations, or optimizing app speed & APK size.

## Core Mandate
Make the app feel **instant, lightweight, and premium** by using shimmer skeletons, optimistic UI, smart caching, pagination, and **minimum-KB vector/WebP assets**.

## Strict Rules

1. **Ultra-Lightweight Images & Icons (Minimum KB First)**
   - **Icons & Illustrations:** Always prefer **SVG / Android VectorDrawable / `ImageVector`** (typically 1–5 KB, infinitely sharp on all screen densities).
   - **Photos & Complex Images:** Always use compressed **WebP** (or AVIF where supported) instead of heavy PNG/JPG — target the **smallest KB size** without visible quality loss.
   - **No Heavy GIFs or Bloated Assets:** Never bundle large uncompressed PNGs or heavy GIFs in the app; use lightweight **Lottie JSON** or animated WebP instead.

2. **Shimmer Skeletons & Optimistic UI (Instant Feel)**
   - Use **Shimmer / Skeleton placeholders** matching the real content layout instead of plain blocking spinners (e.g., Compose Shimmer modifier or Facebook Shimmer for XML Views).
   - Apply **Optimistic UI** for quick actions (like, bookmark, toggle, cart updates) — update UI instantly and roll back cleanly only if the request fails.

3. **Smart Caching, Downsampling & Pagination**
   - Load remote images with **Coil** (Kotlin/Compose) or **Glide** with memory + disk caching, smooth crossfade, and proper target-size downsampling (never decode full 4K images for small thumbnails).
   - Use **pagination** (e.g., Paging 3) for large feeds — load small chunks (15–20 items) instead of huge payloads.
   - Cache key screen data locally (Room / DataStore) so cached content appears instantly on startup while fresh data syncs in the background.

4. **Premium Micro-Interactions & Fast Startup**
   - Use subtle **Haptic Feedback** on key user actions/toggles where appropriate.
   - Use **AndroidX SplashScreen API** and **R8 shrinking** (plus Baseline Profiles for release builds) to keep app startup fast and APK size minimal.

## Pre-Output Check
- [ ] Icons/illustrations use SVG / VectorDrawable; photos use compressed, minimum-KB WebP.
- [ ] Loading states use Shimmer skeletons matching the layout (not plain full-screen spinners).
- [ ] Remote images use caching + downsampling (Coil/Glide), and long lists are paginated.
- [ ] Zero bloated PNG/GIF assets bundled unnecessarily.
