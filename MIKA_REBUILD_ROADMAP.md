# Rebuild Roadmap: Mika → [NEW APP NAME]

> **Status**: Planning — no code changed yet.
> **New app name placeholder**: `[APP_NAME]` / `[ORG]`. Decide before Phase 1 starts.
> **Working branch**: Create `rebrand/[app-name]` from latest `main` + merge dev-preview before starting.
> **Repo location**: `C:\Users\Admin\OneDrive\projects\Mika`

---

## Architectural Audit Summary

### What This Codebase Is

A Kotlin + Jetpack Compose Android AI assistant app. Two Gradle modules:
- **`:core`** (670 Kotlin files) — Pure JVM/Kotlin. Contains AI agent loop, model integrations (OpenAI-compatible), tool/skill system, memory, MCP client, capability abstractions, safety/grounding, miniapp engine, proactive engine. No Android imports. Easily unit-testable.
- **`:app`** (1073 Kotlin files) — Android. All UI (Compose), Android system services (accessibility, shell, phone, TTS/ASR), notification, services, Activities. Depends on `:core`.

`companions/`, `plugins/`, `tools/`, `eval/` are **directory conventions only** — not Gradle modules.

### Key Numbers
| Metric | Count |
|--------|-------|
| Kotlin files (total) | 1,743 |
| App-module top-level packages | 70+ |
| Core-module top-level packages | 65+ |
| Settings screen Kotlin files | 33 |
| Monolithic files >500 lines | 74 |
| Tool/skill prompt markdown files | 200+ |
| `mika_*.md` prompt files (rebrand) | 12 |
| Locale translations | 12 (ar, es, fa, in, ja, ko, pt, ru, tr, vi, zh, zh-Hant) |

---

## Branch State (Do This First — Nothing Else Until Done)

| Branch | Status | Action |
|--------|--------|--------|
| `main` | Latest upstream (commit `34004a8`) | ✅ Base for rebrand |
| `dev-preview` | 8 unique commits ahead of main's ancestor | ⚠️ Merge into rebrand branch first |
| `feat/*` & `fix/*` (55 branches) | Diverging commits vs. `main` & `dev-preview` (some squash-merged upstream, some unique) | ⚠️ Triage & cherry-pick any unmerged features before Phase 1 |
| `main-shlok-pc` | Behind main by ~20 commits, 0 unique commits | 🗑️ Stale - safe to delete |
| `feat/capsule-dynamic-island` | Merged into dev-preview | ✅ Covered |
| `feat/capsule-shortcut-dock` | Merged into dev-preview | ✅ Covered |
| `feat/ui-remaining-card-notes` | Merged into dev-preview | ✅ Covered |
| `fix/telegram-instant-connected` | Merged into dev-preview | ✅ Covered |

**dev-preview unique commits to preserve (8):**
1. `feat(capsule)`: Optional Dynamic Island capsule style
2. `feat(capsule)`: Floating glass dock with 1–4 shortcuts + Settings link
3. `feat(ui)`: Migrate remaining card and page-intro FooterNotes to GroupCard and PageIntro
4. `fix(telegram)`: Probe getUpdates immediately on connect
5. `fix(capsule)`: Clock icon, edge-tuck prevention, theme alpha tokens (3 fix commits)

---

## Complete Rebrand Surface

### Package & App Identity
| Item | Current | Action |
|------|---------|--------|
| Kotlin package prefix | `com.wangzan101.mika` | Rename to `com.[org].[app]` across all 1,743 files |
| `applicationId` | `com.wangzan101.mika` | Update in `app/build.gradle.kts` |
| Root project name | `Mika` | Update `settings.gradle.kts` |
| App name in `strings.xml` | `Mika` | Change to `[APP_NAME]` |
| Build variant names | "Mika Dev", "Mika Logs" | Update in `app/build.gradle.kts` |
| Launcher icon foreground | `mika_launcher_foreground.xml` | Rename + design new icon |
| Launcher art | `mika_launcher_art.png` | Replace with new artwork |
| Color resources | `mika_launcher_background`, `mika_bg` | Rename |
| Signing lineage | `app/signing/mika.lineage` | Rename |
| Gradle sign properties | `mikaRelease*` (4 properties) | Rename |
| Workflow file | `.github/workflows/mika-test-apk.yml` | Rename |

### Tool/Skill Prompts
- 12 `mika_*.md` files in `core/src/main/resources/prompts/tools/` — rename + update content
- `configure-mika/` skill directory — rename to `configure-[app]/`
- `plugin_mika_*` → `tool_[app]_*` string keys across all 12 locale `strings_tools.xml` files
- 2 plugin IDs: `com.mika.purge-lite` and `mika.translate` — rename dirs + manifests

### Companion Programs
- `companions/mika/` → `companions/[app]/`
- `companions/mika-feishu/` → `companions/[app]-feishu/`
- `companions/relay/go.mod` module path update

### Persona/System Prompts
- `renamed.md` — hardcodes "Mika is the name of the app you run in"
- System `identity.md` — verify no hardcoded "Mika" (uses `{{assistant}}` template — good)

---

## Chinese/CJK Cleanup Surface

### Keep (Correct i18n — Do NOT Touch)
- `app/src/main/res/values-zh/strings.xml` — Proper Simplified Chinese translation
- `app/src/main/res/values-b+zh+Hant/strings.xml` — Traditional Chinese
- All other `values-*/strings.xml` locale files
- CJK test fixtures (voice recognition test data)

### Remove/Replace (Code Pollution)
| Location | Type | Count |
|----------|------|-------|
| `settings.gradle.kts` | Chinese comments | 2 blocks |
| `app/build.gradle.kts` | Chinese comments | ~15 blocks |
| `core/build.gradle.kts` | Chinese comments | ~20 blocks |
| `AndroidManifest.xml` | Chinese comments | ~3 blocks |
| `app/src/main/java/**/*.kt` | Source code comments (KDoc) | ~80 files |
| `core/src/main/kotlin/**/*.kt` | Source code comments (KDoc) | ~100 files |
| `AllowanceRoute.kt` lines 41–44 | Hardcoded CN provider name strings | 3 strings |
| Plugin manifests | Chinese tool/skill names | 2 plugins |

### CN-Specific Services (Keep as Optional Regional Providers)
- Volcengine / Doubao ASR
- Alibaba Cloud Bailian ASR
- MiniMax CN (voice)
- Tencent Cloud ASR
- Moonshot/Kimi (model)
- Feishu / Lark channel
- WeChat channel
- 22 CN-app knowledge bases + 17 CN-site knowledge bases

---

## i18n Architecture — English-First, Extensible

### Current State
- `values/strings.xml` has 188 lines — only a subset of all UI strings
- Huge portion of UI strings hardcoded in Kotlin/Compose (`Text("…")` literals)
- 12 locale translation files exist and are well-maintained
- Architecture already extensible — `ui_locale` string resource drives locale logic

### Target State
- ALL user-visible strings in `values/strings.xml`
- `Text("…")` with literals replaced by `stringResource(R.string.key)`
- Lint rule `HardcodedText` enforced as error
- English-first: English default always present before locale translations follow

---

## Code Modernization — Monolithic File Splits

### Top 25 Monolithic Files (>700 lines)
| Lines | File | Split Plan |
|-------|------|------------|
| 1124 | `ui/MainActivity.kt` | Extract nav graph, permission flows, deep links |
| 1005 | `chat/ConversationStore.kt` | Split state / CRUD / persistence |
| 1002 | `chat/ui/ChatScreen.kt` | Extract input bar, message list, top bar |
| 981 | `cap/phone/shell/ShellCallAudio.kt` | Extract audio pipeline |
| 940 | `capsule/region/RegionCaptureOverlay.kt` | Extract canvas + gesture logic |
| 939 | `voice/ui/VoiceCatalogScreen.kt` | Extract provider card, model picker |
| 924 | `settings/ui/SettingsScreen.kt` | Extract each section to its own file |
| 914 | `proactive/ProactiveLearnScreen.kt` | Extract rule list, trigger picker |
| 909 | `core/agent/AgentLoop.kt` | Extract tool dispatcher, turn builder |
| 903 | `browser/UserBrowser.kt` | Extract WebView wrapper, download handler |
| 903 | `calls/ui/CallSettingsScreen.kt` | Delegate to section composables |
| 896 | `cap/web/WebScreen.kt` | Extract toolbar, tab bar, progress |
| 883 | `MikaApp.kt` | Extract service init, companion setup |
| 867 | `selfcheck/AndroidSelfCheck.kt` | Extract check categories |
| 831 | `capsule/region/RegionEdit.kt` | Split by editing mode |
| 830 | `task/TaskRun.kt` | Extract run stages |
| 820 | `voicecall/ui/VoiceCallPage.kt` | Extract overlay, controls, transcript |
| 817 | `files/ui/DeviceFileBrowser.kt` | Extract file item, toolbar |
| 810 | `calls/VolcRealtimeClient.kt` | Extract audio session, state machine |
| 809 | `settings/ui/PhoneSetupScreen.kt` | Delegate to section composables |
| 789 | `voice/ui/VoiceHold.kt` | Extract waveform, controls |
| 787 | `core/device/shell/BuiltinShellEngine.kt` | Extract command router |
| 763 | `core/cap/sandbox/SandboxTools.kt` | Split by tool category |
| 751 | `export/ExportConversationDialog.kt` | Extract format picker, preview |
| 749 | `cap/phone/shell/ShellService.kt` | Extract service lifecycle, command queue |

---

## UI/UX & Settings Overhaul

### Settings — Current Problems
- 924-line monolithic `SettingsScreen.kt` with everything stacked
- Custom enum nav with 34 pages (not NavHost) — fragmented feel
- CN services buried at same level as universal features
- Developer settings mixed in with user settings
- No clear visual hierarchy from home screen

### Settings — Target Hierarchy (8 Sections)
```
Settings Home  (8 icon cards)
├── 1. Assistant          → Identity & Persona, Memory, Proactive, Conversation
├── 2. AI Models          → Chat (primary + fallback), Decision, Image, Video, Voice Input
├── 3. Channels           → Telegram, Discord, Slack  |  [CN] WeChat, Feishu/Lark
├── 4. Device & Phone     → Accessibility, AI Phone Calls, Shell/ADB, Access Rules
├── 5. Capsule            → Dynamic Island style, Shortcut Dock, Widgets
├── 6. Backup & Sync      → Backup/Restore, Relay, Export
├── 7. Privacy & Security → Allowances, Credential Vault, Env Vars
└── 8. Developer          → MCP Servers, Routes, Root Access, Debug Tools
```

### Navigation — Target
- Extract `AppNavGraph.kt` from `MainActivity.kt`
- Sealed class `AppRoute` for all destinations
- Material 3 predictive back gesture
- Consistent `Scaffold` + `TopAppBar` on all screens

---

## Phased Execution Plan

| Phase | Name | Risk | What Changes |
|-------|------|------|-------------|
| 0 | Branch Consolidation & Multi-Agent Setup | Low | Git triage + `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `docs/TASKS.md` |
| 1 | Package & Identity Rebrand | Medium | Names/paths only, no logic |
| 2 | Chinese/CJK Cleanup | Low | Comments + docs only |
| 3 | i18n Architecture | Medium | Extract strings to XML |
| 4 | Code Modularization | Medium | File splits, no logic |
| 5 | UI/UX & Settings Overhaul | High | UI redesign |
| 6 | Verification | — | Audit + test |
| **7** | **New Features & Enhancements** | **Medium** | **New capabilities** |

---

## Phase 7 — New Features & Enhancements

> This phase runs after the app is clean, rebranded, and working. Add new value on top of a solid foundation.

### 7A — Architecture Modernization

**Dependency Injection with Hilt**
- Currently: manual DI in `MikaApp.kt` (883 lines of initialization)
- Target: Hilt modules for each layer — `CoreModule`, `RepositoryModule`, `ViewModelModule`
- Why: Easier testing, cleaner scoping, faster onboarding for contributors
- Tasks: Add Hilt plugin to `app/build.gradle.kts`, create `@HiltAndroidApp`, create modules per feature package

**ViewModel per Screen**
- Currently: state management is mixed (some uses `remember`, some uses objects in Application class)
- Target: Every screen backed by a `@HiltViewModel` with `StateFlow<UiState>` + `sealed class UiEvent`
- Priority screens first: `ChatViewModel`, `SettingsViewModel`, `VoiceCatalogViewModel`

**Proper Gradle Feature Modules**
- Currently: everything in `:core` + `:app`
- Target: Extract `:feature:chat`, `:feature:settings`, `:feature:voice`, `:feature:calls`, `:feature:capsule`
- Why: Faster incremental builds (only changed modules recompile), clearer ownership
- Do this AFTER the codebase is clean — not during rebrand

**Kotlin Flow standardization**
- Audit all usages of `LiveData` and callback-based patterns in `:app`
- Migrate to `StateFlow` / `SharedFlow` throughout
- Use `collectAsStateWithLifecycle()` in all Compose screens

### 7B — Visual & UX Enhancements

**Material You — Dynamic Color (Android 12+)**
- Currently: static color scheme
- Target: Pull wallpaper-based palette using `DynamicColors.applyToActivitiesIfAvailable()`
- Fallback: Keep current static palette for Android 11 and below
- Effort: Low — 1 line to enable + test color harmony across screens

**Spring-physics Animations Throughout**
- Audit all `AnimatedVisibility`, `AnimatedContent`, screen transitions
- Replace linear/tween animations with spring specs for natural feel
- Priority: Chat message appear/disappear, settings section expand, capsule animations

**Edge-to-Edge + Window Insets**
- Ensure `WindowCompat.setDecorFitsSystemWindows(window, false)` is set
- All screens use `WindowInsets` padding correctly (keyboard avoidance, navigation bar)
- Especially important for the capsule overlay and voice call screen

**Refined Typography Scale**
- Audit font sizes/weights across the app against Material 3 type scale
- Ensure heading hierarchy is consistent: `displaySmall` → `titleLarge` → `bodyLarge` → `labelMedium`

**Dark Mode Polish**
- Full audit of all color usages in dark mode (`values-night/`)
- Surface any colors that look wrong in dark theme
- Ensure capsule + overlay screens look correct in both modes

### 7C — New User Experience Features

**User-Customizable AI Name & Wake-Word ("Hey [Name]")**
- Allow users to rename the assistant in Settings (with `[APP_NAME]` as the default)
- Propagate the custom name dynamically into `{{assistant}}` prompts, UI labels, and Siri-style voice/call wake-up triggers

**First-Launch Onboarding Flow**
- Currently: app opens straight to chat with no guidance
- Target: 3–4 screen onboarding: welcome → model setup (API key) → permissions explainer → first chat
- Composable `OnboardingNavGraph.kt` triggered only on first install
- Skippable but surfaces the most important setup step (API key) so app works immediately

**App Shortcuts (Long-press on Launcher Icon)**
- Static shortcuts: "New Chat", "Voice Mode"
- Dynamic shortcuts: last 3 open conversations
- Implementation: `shortcuts.xml` + `ShortcutManager` in `AppServiceInit.kt`

**Home Screen Widgets**
- Widget 1: "New Chat" launch button (small, 1×1)
- Widget 2: Capsule/task status mini-view (medium, 2×1)
- Implementation: `AppWidgetProvider` + Glance (Jetpack Compose for widgets)

**Share Target Integration**
- Handle `ACTION_SEND` intents — when user shares text/image/file from another app, receive it in chat
- Register in `AndroidManifest.xml` as share target
- Opens chat with the shared content pre-attached

**In-App Update Check**
- Check GitHub Releases API for new version on app start (once per day)
- Show non-intrusive banner in Settings › About if update available
- Link to release page (not Play Store — this is sideloaded/OSS)

**Quick Reply Notification Actions**
- Notification for "AI answered a call" already exists
- Add inline reply action to channel notifications (Telegram/Discord/Slack messages)
- Use `RemoteInput` for direct reply from notification shade

### 7D — Power-User & Developer Features

**Biometric Unlock for Sensitive Data**
- Use `BiometricPrompt` before showing API keys, credential screens, or performing payment actions
- Tie to existing `Privacy & Security` settings section
- Optional toggle: "Require biometrics for sensitive settings"

**Global Search**
- Search across: conversations, memory entries, tasks/schedules, settings, skills
- Already have `SettingsSearchIndex.kt` as a foundation — extend to all data sources
- Surface via `SearchBar` in the main navigation drawer

**Conversation Export Enhancements**
- Currently: `ExportConversationDialog.kt` exists (751 lines)
- Add formats: Markdown, PDF (via WebView print), JSON
- Add "Export all conversations" bulk option in Backup settings

**Task History & Analytics**
- Summary view: tasks completed this week/month, by type, success rate
- Already have `RunTraceSection.kt` and `UsageScreen.kt` — build on them
- Chart: simple Compose Canvas bar chart (no external charting lib needed)

**MCP Server Marketplace**
- Currently `McpScreen.kt` shows configured servers
- Add a "discover" tab: curated list of popular MCP servers with 1-tap install
- JSON config hosted at a URL you control (or bundled in assets)

**Keyboard Shortcuts (External Keyboard / Desktop)**
- For users running Android on a desktop or using a keyboard cover
- Common shortcuts: `Ctrl+N` = new chat, `Ctrl+/` = focus search, `Ctrl+,` = open settings

### 7E — Performance

**Compose Compiler Metrics**
```bash
./gradlew :app:assembleDebug -P kotlin.experimental.tryK2=true \
  -Pandroidx.compose.compiler.plugins.kotlin.enableMetricsReport=true
```
- Review `app/build/compose_metrics/` for skippable vs. non-skippable composables
- Fix top 10 recomposition-heavy composables (likely `ChatScreen`, `MessageList`, `SettingsScreen`)

**Lazy Loading for Large Lists**
- `ConversationStore.kt` loads all conversations — paginate with `LazyColumn` + `Pager`
- Voice catalog: lazy-load provider cards
- File browser: use `LazyColumn` with `loadMore` trigger

**App Startup Profiling**
- Use `Jetpack Startup` library to defer non-critical init from `Application.onCreate()`
- Measure cold start time before/after: target < 300ms to first frame
- Candidates for deferral: MCP client init, skill index loading, companion setup

**Memory Profiling**
- Use Android Studio Memory Profiler during long chat sessions
- Look for: bitmap leaks in capsule overlay, retained ViewModels after navigation pop
- Fix top leaks identified

### 7F — Quality & Testing

**CI/CD Modernization (GitHub Actions)**
- Separate jobs: `lint`, `unit-test`, `build-debug`, `build-release` (run in parallel)
- Matrix: test on API 29 + API 35 emulators
- Automated release: on tag push, build + attach APKs to GitHub Release
- Size check: fail if APK grows by >5% unexpectedly

**Unit Test Coverage**
- Core module: aim for 70%+ coverage (currently has good test infrastructure)
- Key untested areas: `AgentLoop.kt` decision branches, `IrreversibleDetector.kt` edge cases
- Use `MockWebServer` (already a dependency) for network layer tests

**UI Screenshot Tests**
- Use `Paparazzi` (Airbnb) for Compose screenshot tests — no device needed
- Cover: `SettingsScreen` home, `ChatScreen` with messages, settings sections
- Run in CI to catch visual regressions

**Accessibility Audit**
- Run TalkBack on every screen — ensure all interactive elements have `contentDescription`
- Check color contrast ratios (WCAG AA minimum)
- Test keyboard navigation with physical keyboard
- Use `AccessibilityService` self-test already in the codebase as a model

---

## Decisions Needed Before Starting

| Decision | Options | Status |
|----------|---------|--------|
| New app name | Shortlist (`Ezer`, `Tandem`, `Tiro`, `Deft`, etc.) | ⏳ Pending final lock (`[APP_NAME]`) |
| New package | `com.[org].[app]` | ⏳ Pending final name |
| Clean Git history vs. keep upstream | Fresh squashed repo / Keep history | ⏳ Pending decision |
| Keep Feishu companion | Keep / Remove | Keep — Lark has international users |
| Keep Volcengine ASR | Keep as regional / Remove | Keep — valid option for CN users |
| Docs strategy | English-only / Keep `docs/zh/` | Flatten to English-primary + archive CN |
| Signing key | Fresh key / Keep lineage | Keep lineage (seamless update path) |
| Phase 7 DI approach | Hilt / Manual / Koin | Hilt — standard for AOSP Android |
| Phase 7 test framework | JUnit4 / JUnit5 | Keep JUnit4 (already in use) |

### Why `[APP_NAME]` is changeable later
The entire app is built name-agnostic:
- UI: every string goes through `R.string.app_name` (and user-customizable preference) - one value change renames everywhere
- AI prompts: use `{{assistant}}` template variable - persona layer handles it
- Package: `com.[org].[app]` -> rename via Android Studio Refactor in one pass
- If the team votes for a different name: 1 hour of work, not a week

---

## Anti-Patterns to Avoid

- Do NOT mix phase tasks — rebrand must complete before CJK cleanup, etc.
- Do NOT refactor logic during rename passes — rename only
- Do NOT remove `values-zh/strings.xml` or any locale translation file
- Do NOT use `//noinspection HardcodedText` to suppress — fix the string
- Do NOT introduce Hilt or new architecture patterns before Phase 4 is done
- Do NOT commit with broken builds — each phase ends with green build
- Do NOT create new Gradle feature modules before the codebase is clean (Phase 4+)

---

*Generated December 2026 from deep architectural audit of Mika codebase.*
*Covers: 1,743 Kotlin files, 200+ prompt/skill files, 13 locale files, 70+ app packages, 74 monolithic files.*

---

## Appendix — Alternative Name Candidates

> Current placeholder: **`[APP_NAME]`** (pending final selection). Any of these work - the app is built to rename in one pass.

| Name | Origin | Meaning | Why it works |
|------|--------|---------|--------------|
| **Tiro** ✅ | Latin | Cicero's personal secretary who invented shorthand to keep up with him. Also means "recruit/beginner." | The best historical analogue for a personal AI assistant. Has a real story. |
| **Ezer** | Hebrew | "helper, aid" — appears in Genesis as the original word for a companion | Deep meaning, unusual as a name, not cringe |
| **Tandem** | Latin | "at length / together at the same time" — working in coordination | Collaborative framing — you and the AI in tandem |
| **Deft** | Old English | "gentle, apt, skillful" | Clean English word as a name. Exactly what a good assistant should be. |
| **Lore** | Old English | "accumulated knowledge, tradition, stories" | The AI builds up lore about you and the world. Pop culture resonance (game lore, etc.) |
| **Faro** | Portuguese/Spanish | "lighthouse" — something that guides through darkness | Navigation/guidance framing. Universal, no cultural baggage. |
| **Keen** | Old English | "sharp, eager, perceptive" | Understated. Works as a name. Clear meaning. |
| **Helm** | Old English | "steering wheel of a ship" | You're at the helm — the AI handles the course for you. |
| **Crux** | Latin | "the decisive/essential point of a matter" | An AI that cuts to the crux. Sounds sharp. |
| **Opus** | Latin | "a work, a creation" | Your tasks are your opus. The AI handles them. Has weight to it. |
| **Verve** | French/Latin | "energy, enthusiasm, vivacity" | What a great assistant should have. Unusual as a name. |
| **Envoy** | French/Latin | "one sent on a mission, acting on behalf of another" | Literally the job description of this AI. |
| **Hone** | Old English | "to sharpen to its finest edge" | The AI hones your work and life. Unexpected as a name. |
| **Poise** | Latin via French | "calm, balanced readiness" | Collected and capable. Understated. |
| **Veda** | Sanskrit | "knowledge, wisdom" — the ancient Indian body of knowledge | Clean, short, meaningful, non-cringe, universally accessible |
| **Lumen** | Latin | "light, unit of illumination" | Clarity, illumination. Slightly startup-y but clean. |
| **Iter** | Latin | "journey, path, route" | The AI is your path through tasks. Obscure but interesting. |
| **Forge** | Old English | "a place where things are made and shaped" | The AI forges your work. Strong image. |
| **Faber** | Latin | "craftsman, maker, one who works with skill" | *Homo faber* — humans defined by their making. The AI as a maker. |
| **Nix** | Latin/German | "nothing / water sprite" | Short, decisive, slightly edgy. Works as a name. |
| **Rove** | Scandinavian | "to wander, to explore" | The AI browses, searches, goes places for you. |
