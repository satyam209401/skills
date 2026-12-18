# Role 18: Centralized API Base URL & Endpoints Registry

> **Priority:** `HIGH (ON-DEMAND)` — Load whenever adding, editing, or integrating any backend API call in the app.

## Core Mandate
Keep **one centralized API file** holding a single **`BASE_URL`** and **all API endpoints** in one place — never hardcode raw URLs or duplicate endpoint strings inside screens, ViewModels, or components.

## Strict Rules

1. **Single `BASE_URL` in One Place**
   - Define `BASE_URL` once inside a dedicated API endpoints file (e.g., `ApiEndpoints.kt`, `apiEndpoints.ts`, or `api_endpoints.dart`) — ideally wired to `BuildConfig` / environment config for debug vs. release.
   - Never repeat the domain/base URL in individual API calls.

2. **All Endpoints Together in One File**
   - Register every endpoint in that same centralized file, cleanly grouped by feature (e.g., `Auth`, `User`, `Home`, `Orders`).
   - Example:
     ```kotlin
     object ApiEndpoints {
         const val BASE_URL = "https://api.example.com/v1/"

         // Auth
         const val LOGIN = "auth/login"
         const val REGISTER = "auth/register"

         // User
         const val PROFILE = "user/profile"
     }
     ```

3. **Zero Scattered URLs**
   - Every network service, repository, or API helper MUST reference constants from the centralized endpoints file.
   - Whenever a new API is added, register its endpoint in the centralized API file first before calling it.

## Pre-Output Check (Must Pass 100%)
- [ ] Only one `BASE_URL` exists in the centralized API endpoints file.
- [ ] Every API endpoint is declared in that same centralized file (grouped clearly).
- [ ] Zero raw hardcoded API URLs are scattered in screens, ViewModels, or components.
