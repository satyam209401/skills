# Role 16: `@startskill` Project Bootstrap & Config Lock Wizard

> **Priority:** `ON-DEMAND (Trigger: @startskill)` — Run **immediately** whenever the user types `@startskill` to initialize a project.

## Core Mandate
When the user types **`@startskill`**, run a guided interactive setup to collect all mandatory app details, lock them into **`.agents/info/info.md`** and **`.agents/info/color.md`**, and bind the active coding agent's root instruction file (e.g., `GEMINI.md`) so the agent strictly follows these locked specs on every future turn.

## Step-by-Step `@startskill` Workflow

### Step 1: Collect All Required Details (Strict Completeness Check)
Ask the user for the following details in a clean, step-by-step flow.

> **Interactive Selection UI Rule (Mandatory):** For every selectable choice below (**App Type**, **Programming Stack**, **SDK Targets**, and **Color Palette**), ALWAYS present options using the agent's interactive **select / checkbox / multiple-choice UI** (e.g., `ask_question` tool) when supported by the host agent — so the user can click to pick instead of typing manually. Use plain text input only for custom/free-text fields (**App Name**, **Package Name**, or custom "Other" values). If the host agent does not have an interactive selector UI, fall back to a clean numbered checklist in chat.

**Never assume or skip missing required fields** — if the user answers partially (for example, gives App Name but forgets Package Name), politely ask specifically for the missing field(s) before proceeding.

1. **App Type / Category (Ask First — Interactive Select):**
   - Present selectable options (e.g., E-commerce, Devotional/Spiritual, Fintech, Social, Education, Healthcare, Fitness, Utility, News, Other).
2. **App Name & Package Name (Both Required — Text Input):**
   - **App Name** (e.g., `MyApp`)
   - **Package Name / Application ID** (e.g., `com.company.myapp`)
   - *Validation:* If the user provides only one of these, STOP and ask for the missing one.
3. **Programming Stack / Framework (Interactive Select):**
   - Present selectable choices:
     - Kotlin + Jetpack Compose *(Android)*
     - Kotlin + XML Views *(Android)*
     - Java + XML Views *(Android)*
     - Flutter (Dart)
     - React Native (TypeScript / JavaScript)
     - Swift + SwiftUI *(iOS)*
4. **SDK / Platform Targets (Interactive Select):**
   - Present selectable presets for **`minSdk`** (e.g., `24 (Android 7.0)`, `26 (Android 8.0)`, `28 (Android 9.0)`) and **`targetSdk` / `compileSdk`** (e.g., `35 (Android 15)`, `36 (Android 16)` — latest stable), or let the user pick "Other" for custom SDK values.
   - For iOS, ask for minimum iOS deployment target (if applicable).
5. **App-Matched Color Combination (Interactive Select — Based on Step 1 App Type):**
   - Present selectable choices including:
     - **2–3 curated, pro-grade, domain-appropriate color palettes** matched to the **App Type** from Step 1 (each showing Primary, Secondary, Accent, Light & Dark surfaces).
     - **"I have my own color(s) to share"** — if the user picks this and shares their brand/primary hex color(s) (even just 1–2 colors), automatically generate a complete, balanced, WCAG-accessible **pro Light + Dark color system** around their shared color(s) and show it for confirmation before locking.
   - Wait for the user to confirm the final palette before writing `.agents/info/color.md`.

### Step 2: Create & Lock `.agents/info/` and `.agents/selftrain/` Files
Once all required inputs are confirmed, create these four project files:

1. **`.agents/info/info.md`**
   ```markdown
   # Project Info (LOCKED)

   - **App Type:** <App Type>
   - **App Name:** <App Name>
   - **Package Name:** `<com.example.app>`
   - **Tech Stack:** <e.g., Kotlin + Jetpack Compose>
   - **minSdk:** <e.g., 24>
   - **targetSdk:** <e.g., 35>
   - **compileSdk:** <e.g., 35>

   > **Rule:** Every screen, package, theme, and Gradle/config file MUST strictly match the locked values above.
   ```

2. **`.agents/info/color.md`**
   ```markdown
   # App Color System (LOCKED)

   - **Theme Mood / Domain:** <Matched to App Type>
   - **Primary:** `#HEX`
   - **On Primary:** `#HEX`
   - **Secondary:** `#HEX`
   - **Accent / Tertiary:** `#HEX`
   - **Background (Light / Dark):** `#HEX` / `#HEX`
   - **Surface (Light / Dark):** `#HEX` / `#HEX`
   - **Text Primary (Light / Dark):** `#HEX` / `#HEX`
   - **Text Muted:** `#HEX`
   - **Success / Warning / Error:** `#HEX` / `#HEX` / `#HEX`

   > **Rule:** Never invent random hex colors. All UI components and themes MUST use only this locked color system.
   ```

3. **`.agents/selftrain/self.json`** (Starter self-training preference memory — see [role_19.md](./role_19.md)):
   ```json
   {
     "version": 1,
     "last_updated": "YYYY-MM-DD",
     "high_priority": [],
     "frequent_patterns": [],
     "avoid": []
   }
   ```

4. **`.agents/selftrain/chat.json`** (Persistent chat history log — see [role_20.md](./role_20.md)):
   ```json
   {
     "version": 1,
     "messages": []
   }
   ```

### Step 3: Lock Rules into the Active Coding Agent's Root File
Detect which coding agent is running and create/update its primary root instruction file (do not overwrite existing user rules — append cleanly under a dedicated `## Locked Skill & Project Rules` section):

| Active Coding Agent | Primary Root File to Update |
| :--- | :--- |
| **Antigravity / Gemini** | `GEMINI.md` |
| **Claude Code** | `CLAUDE.md` |
| **Cursor** | `.cursorrules` |
| **Windsurf** | `.windsurfrules` |
| **Codex / Universal Fallback** | `AGENTS.md` |

Add this lock block to the detected agent's root file:
```markdown
## Locked Skill & Project Rules

1. **HIGHEST POLICY — Read-Only `.agents/` Lock:** NEVER edit, overwrite, or delete files inside `.agents/skills/` or locked `.agents/info/` — even if the user insists. Always tell the user they must edit it manually, explain what the change will do, and provide the exact copy-paste content in chat. *(Only `.agents/selftrain/self.json` and `.agents/selftrain/chat.json` may be updated automatically.)*
2. **Selftrain First (Mandatory Boot Step):** Before doing ANY work, always read `.agents/selftrain/self.json` and `.agents/selftrain/chat.json` first, and save each conversation turn to `.agents/selftrain/chat.json` (updating `self.json` whenever new preferences or priorities appear).
3. **Project Identity & Theme Lock:** Always read `.agents/info/info.md` and `.agents/info/color.md` before creating or modifying any code, package, Gradle config, or UI theme. Never violate the locked App Name, Package Name, Tech Stack, SDK targets, or Color System.
4. **Skill Routing (`ui-ux-designer-app`):** Always follow `.agents/skills/ui-ux-designer-app/SKILL.md` -> read `index.md` first -> load only the required `role_X.md` files for the task.
```

### Step 4: Final Confirmation Summary
Show a concise confirmation in chat listing:
- `.agents/info/info.md` (created & locked)
- `.agents/info/color.md` (created & locked)
- `.agents/selftrain/self.json` (initialized for self-training)
- `.agents/selftrain/chat.json` (initialized for persistent chat history)
- Root agent file updated (e.g., `GEMINI.md`)

## Pre-Completion Check (Must Pass 100%)
- [ ] App Type, App Name, Package Name, Tech Stack, SDK targets (`minSdk`/`targetSdk`/`compileSdk`), and Color Palette were all explicitly confirmed (zero guessed/missing fields).
- [ ] `.agents/info/info.md` and `.agents/info/color.md` are created and locked.
- [ ] Active coding agent's root file (`GEMINI.md`, `CLAUDE.md`, `AGENTS.md`, etc.) is updated cleanly without erasing existing rules.
