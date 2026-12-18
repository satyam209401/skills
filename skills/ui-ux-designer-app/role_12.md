# Role 12: Google Play Compliant `privacy_policy.html` (Manifest-Driven)

> **Priority:** `ON-DEMAND` — Load **only** when creating, updating, or auditing `privacy_policy.html` or app privacy compliance.

## Core Mandate
Generate or update a clean, standalone **`privacy_policy.html`** by inspecting the actual `AndroidManifest.xml` and project dependencies so the policy matches the real app 100% and passes **Google Play Console** review (including Data Safety alignment) without rejections.

## Strict Workflow

1. **Inspect Real App Permissions & SDKs First (Never Guess)**
   - Read `AndroidManifest.xml` and list every declared `<uses-permission>`, `<uses-feature>`, and service/receiver.
   - Check dependency files (`build.gradle` / `build.gradle.kts`, `libs.versions.toml`, `package.json`, or `pubspec.yaml`) to detect real third-party SDKs (e.g., Firebase Auth/Firestore/Analytics/Crashlytics, AdMob, Google Sign-In, Razorpay/Stripe, OneSignal, Maps, etc.).
   - Check whether the app supports user accounts, uploads, location, camera, microphone, push notifications, or analytics.
   - Ask the user for any missing required details before finalizing: **App Name**, **Developer/Company Name**, **Support/Contact Email**, and **Account Deletion URL/process** (if the app has accounts). Never invent fake contact details.

2. **Include All Google Play Mandatory Sections**
   - **Header:** App Name, Developer/Company Name, and Effective / Last Updated Date.
   - **Permissions & Why We Use Them:** Map each real permission from `AndroidManifest.xml` to a clear, plain-English reason (e.g., `CAMERA`, `POST_NOTIFICATIONS`, `ACCESS_FINE_LOCATION`, `READ_MEDIA_IMAGES`, `INTERNET`).
   - **Information Collected & Used:** Accurately describe personal data, device/log data, and app activity (aligned with Google Play's **Data Safety** form).
   - **Third-Party Services & SDKs:** List **only** the third-party services actually present in the project, with links to their official privacy policies.
   - **Data Security & Retention:** Explain how data is protected in transit (HTTPS/TLS) and how long it is retained.
   - **Account & Data Deletion:** Provide clear steps to delete user account and associated data (mandatory by Google Play if account creation exists).
   - **Children's Privacy:** State age policy clearly (e.g., under 13 / COPPA & Google Play Families compliance).
   - **Changes to This Policy & Contact Us:** Clear contact email and update notice.

3. **Output Clean, Host-Ready `privacy_policy.html`**
   - Single, self-contained, responsive HTML file (clean semantic HTML + minimal inline CSS) that renders cleanly on mobile and desktop and can be hosted directly on GitHub Pages or any website for Play Console.
   - Zero external CSS/JS CDN dependencies required for rendering.

## Pre-Output Check (Must Pass 100%)
- [ ] `AndroidManifest.xml` and dependency files were actually inspected.
- [ ] Every declared permission and real third-party SDK is accurately covered (zero hallucinated SDKs, zero missed permissions).
- [ ] Google Play Data Safety, Children's Privacy, Account/Data Deletion, and real Contact Email are included.
- [ ] `privacy_policy.html` is standalone, mobile-responsive, and ready to publish.
