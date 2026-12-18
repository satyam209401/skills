# Role 15: Latest Stable Android Packages & Dependencies

> **Priority:** `HIGH` — Whenever adding, updating, or configuring Android Gradle plugins, SDKs, or library dependencies.

## Core Mandate
Always verify and install the **latest stable versions** of Android packages, Gradle plugins, and libraries — never rely on outdated versions from memory or legacy templates.

## Strict Rules

1. **Always Use Latest Stable Releases**
   - Before adding or upgrading any Android dependency (AGP, Kotlin, Jetpack Compose BOM, Material 3, AndroidX, Navigation, Lifecycle, Room, Coil, Retrofit/OkHttp, Firebase BOM, etc.), verify its **latest stable release** from official sources (Maven Central / Google Maven / AndroidX releases).
   - Do **not** install `alpha`, `beta`, or `rc` pre-release versions unless the user explicitly asks for them.

2. **Use Version Catalogs & BOMs Cleanly**
   - Keep versions centralized in `gradle/libs.versions.toml` when the project uses a Version Catalog.
   - Prefer official BOMs (e.g., `androidx.compose:compose-bom`, `com.google.firebase:firebase-bom`) so related artifacts stay version-aligned.

3. **Zero Deprecated or Legacy Libraries**
   - Avoid deprecated APIs and legacy libraries (e.g., never use legacy Support Library, deprecated `Accompanist` modules that have moved into official Compose/AndroidX, or legacy Material 2 in Material 3 projects).

4. **Check Compatibility Before Sync**
   - Ensure Kotlin, Android Gradle Plugin (AGP), Gradle wrapper, `compileSdk`, and Compose Compiler versions are mutually compatible so builds stay green.

## Pre-Output Check
- [ ] Every newly added or updated dependency uses its verified latest stable version.
- [ ] No unintended `alpha`/`beta`/`rc` or deprecated libraries were added.
- [ ] Version catalog (`libs.versions.toml`) / BOMs are kept clean and consistent.
- [ ] Kotlin, AGP, and SDK compatibility was checked.
