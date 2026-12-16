# Rebuild Task List
# Mika → [APP_NAME] — Numbered Execution Tasks

> Execute phases in order. Each task has a **Checkpoint** — do not proceed until it passes.
> Repo: `C:\Users\Admin\OneDrive\projects\Mika`
> Build all from that repo. This file is the reference plan only.

---

## PHASE 0 — Branch Consolidation

**[x] T-01** ~~Decide new app name~~ — **LOCKED: Tiro** (`com.shlok.tiro`)
- App name: `Tiro`
- Org/package: `com.shlok`
- Full package: `com.shlok.tiro`
- applicationId: `com.shlok.tiro`
- Create `.env.rebrand` at repo root (add to `.gitignore`):
  ```
  APP_NAME=Tiro
  APP_PACKAGE=com.shlok.tiro
  APP_ID=com.shlok.tiro
  COMPANION_DIR=tiro
  ```
- **If team renames later**: change `app_name` in `strings.xml` + package rename in Android Studio. ~1 hour total. The whole app reads from `R.string.app_name` and `{{assistant}}` template — nothing else to hunt down.

**[ ] T-02** Create rebrand branch:
```bash
git checkout main
git pull origin main
git checkout -b rebrand/[app-name]
```

**[ ] T-03** Merge dev-preview unique commits onto rebrand branch:
- dev-preview has 8 commits ahead of main (Dynamic Island capsule, floating glass dock, card notes UI migration, telegram instant-connect fix)
```bash
git merge dev-preview
# Or cherry-pick: git cherry-pick 58eacb94 44f80568 8d9c2f73 bf63ba59 8e74ad51 1c462573
```
- Resolve any conflicts (should be minimal — all UI-only changes)
- Verify build: `./gradlew assembleDebug`

**[ ] T-04** Tag the pre-rebrand point:
```bash
git tag pre-rebrand
```

**[ ] T-05** Confirm main-shlok-pc is fully merged (it has 0 unique commits):
```bash
git log --oneline main-shlok-pc ^main
# Should output nothing — branch is safe to delete
```

**CHECKPOINT-0**: `./gradlew assembleDebug` passes. All dev-preview features present. `git log --oneline -10` shows the merged capsule/telegram commits.

---

## PHASE 1 — Package & Identity Rebrand

### 1A — Build Config & Gradle

**[ ] T-10** Edit `settings.gradle.kts`:
- Line 5: Translate Chinese comment → `// GCS mirror as fallback for GitHub Actions rate-limits on Maven Central`
- Line 15: Same translation for second occurrence
- Line 19: `rootProject.name = "[APP_NAME]"`

**[ ] T-11** Edit `app/build.gradle.kts`:
- Line 15: `namespace = "[APP_PACKAGE]"`
- Line 19: `applicationId = "[APP_ID]"`
- Line 77: `resValue("string", "app_name", "[APP_NAME] Dev")`
- Line 97: `resValue("string", "app_name", "[APP_NAME] Logs")`
- Lines 176–178: Rename `mikaRelease*` → `[app]Release*` (4 Gradle property names)
- Line 184: Rename `signing/mika.lineage` → `signing/[app].lineage`
- Lines 184–207: Update all `mika` references in the signing task block
- Translate all Chinese comments to English (or remove redundant ones)

**[ ] T-12** Edit `core/build.gradle.kts`:
- Lines 63, 75, 93, 195: Update `com.wangzan101.mika.core.*` mainClass references to `[APP_PACKAGE].*`
- Translate all Chinese comments to English

**[ ] T-13** Rename signing file:
```bash
git mv app/signing/mika.lineage app/signing/[app].lineage
```

**[ ] T-14** Update `~/.gradle/gradle.properties` (manual step — user does this locally):
```
# Change:
mikaReleaseStoreFile=...
mikaReleaseStorePassword=...
mikaReleaseKeyAlias=...
mikaOldStoreFile=...
# To:
[app]ReleaseStoreFile=...
[app]ReleaseStorePassword=...
[app]ReleaseKeyAlias=...
[app]OldStoreFile=...
```

### 1B — Kotlin Package Rename (All 1,743 files)

**[ ] T-15** In Android Studio:
- Right-click `com.wangzan101.mika` in Project panel
- Refactor → Rename → rename to `[APP_PACKAGE]`
- Select: "Rename package", "Search in comments and strings" OFF (strings.xml updates separately)
- Let Android Studio update all 1,743 `.kt` files automatically

**[ ] T-16** Verify AndroidManifest component declarations still use relative names:
- `.ui.MainActivity` ✓
- `.self.SelfNotificationActivity` ✓
- `.takeover.TakeoverActivity` ✓
- `.ui.viewer.FileViewerActivity` ✓
- `.miniapp.MiniAppActivity` ✓
- `.miniapp.MiniAppImportActivity` ✓
- If any became fully-qualified during rename, change back to dot-relative

**[ ] T-17** Verify build still compiles:
```bash
./gradlew :app:compileDebugKotlin :core:compileKotlin
```

### 1C — Resource & Asset Files

**[ ] T-18** Rename launcher drawable files:
```bash
git mv app/src/main/res/drawable/mika_launcher_foreground.xml \
       app/src/main/res/drawable/[app]_launcher_foreground.xml
git mv app/src/main/res/drawable-nodpi/mika_launcher_art.png \
       app/src/main/res/drawable-nodpi/[app]_launcher_art.png
```
- Update `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml` reference to `@drawable/[app]_launcher_foreground`

**[ ] T-19** Edit `app/src/main/res/values/colors_launcher.xml`:
- Rename color `mika_launcher_background` → `[app]_launcher_background`
- Update all references in XML and Kotlin

**[ ] T-20** Edit `app/src/main/res/values/themes.xml`:
- Rename color reference `mika_bg` → `[app]_bg`
- Update all usages

**[ ] T-21** Design new launcher icon (creative step):
- Replace `[app]_launcher_foreground.xml` vector content with new icon design
- Replace `[app]_launcher_art.png` with new artwork (1024×1024 PNG minimum)
- Keep `ic_notification.xml` style consistent with new icon language

### 1D — strings.xml Updates (All 13 locale files)

**[ ] T-22** Edit `app/src/main/res/values/strings.xml` (English base):
- Line 20: `app_name` → `translatable="false">[APP_NAME]`
- Line 21: `a11y_service_description` — replace 3× "Mika" → "[APP_NAME]"
- Line 33: `takeover_move_back_failed` — "Mika's screen" → "[APP_NAME]'s screen"
- Line 40: `no_answer_note` — "Mika will go on" → "[APP_NAME] will go on"
- Line 41: `input_too_late` — "Mika went on" → "[APP_NAME] went on"
- Line 148: `terminal_task_running` — "Mika is working" → "[APP_NAME] is working"
- Line 186: `desk_task_not_started` — "Open Mika" → "Open [APP_NAME]"

**[ ] T-23** Rename `tool_mika_*` string keys in ALL 13 locale resource dirs:
Rename these 12 keys in every `strings_tools.xml`:
- `tool_mika_status` → `tool_[app]_status`
- `tool_mika_open_screen` → `tool_[app]_open_screen`
- `tool_mika_open_file` → `tool_[app]_open_file`
- `tool_mika_notify` → `tool_[app]_notify`
- `tool_mika_copy` → `tool_[app]_copy`
- `tool_mika_open_in_browser` → `tool_[app]_open_in_browser`
- `tool_mika_search_in_browser` → `tool_[app]_search_in_browser`
- `tool_mika_sites` → `tool_[app]_sites`
- `tool_mika_user_page` → `tool_[app]_user_page`
- `tool_mika_login_site` → `tool_[app]_login_site`
- `tool_mika_confirm_login` → `tool_[app]_confirm_login`
- `tool_mika_favorites` → `tool_[app]_favorites`

Apply to all dirs: `values/`, `values-ar/`, `values-es/`, `values-fa/`, `values-in/`, `values-ja/`, `values-ko/`, `values-pt/`, `values-ru/`, `values-tr/`, `values-vi/`, `values-zh/`, `values-b+zh+Hant/`

Also update all Kotlin files that reference these string resource keys by name.

**[ ] T-24** Update "Mika" in all 12 non-English locale `strings.xml` files:
- Lines containing "Mika" as embedded app name → replace with "[APP_NAME]"
- Priority keys: `a11y_service_description`, `no_answer_note`, `input_too_late`, `terminal_task_running`, `desk_task_not_started`

### 1E — Tool/Skill Prompt Files

**[ ] T-25** Rename 12 `mika_*.md` prompt files in `core/src/main/resources/prompts/tools/`:
```bash
git mv mika_confirm_login.md [app]_confirm_login.md
git mv mika_copy.md [app]_copy.md
git mv mika_favorites.md [app]_favorites.md
git mv mika_login_site.md [app]_login_site.md
git mv mika_notify.md [app]_notify.md
git mv mika_open_file.md [app]_open_file.md
git mv mika_open_in_browser.md [app]_open_in_browser.md
git mv mika_open_screen.md [app]_open_screen.md
git mv mika_search_in_browser.md [app]_search_in_browser.md
git mv mika_sites.md [app]_sites.md
git mv mika_status.md [app]_status.md
git mv mika_user_page.md [app]_user_page.md
```

**[ ] T-26** Update internal content of renamed prompt files:
- Each renamed `.md` may reference `mika_` prefixed tool names inside
- Replace `mika_` → `[app]_` within each file's content

**[ ] T-27** Update Kotlin code that loads tool prompts by filename:
```bash
grep -rn "mika_" --include="*.kt"
# Update all filename references in tool registration / prompt loading
```

### 1F — Skill Directory

**[ ] T-28** Rename configure-mika skill:
```bash
git mv core/src/main/resources/skills/configure-mika \
       core/src/main/resources/skills/configure-[app]
```
- Edit `SKILL.md` inside: change skill name, any "mika" references in content

### 1G — Plugin IDs & Manifests

**[ ] T-29** Rename plugin `com.mika.purge-lite`:
```bash
git mv plugins/com.mika.purge-lite plugins/com.[app].purge-lite
```
Edit `manifest.json`:
- `"id"`: `"com.mika.purge-lite"` → `"com.[app].purge-lite"`
- `"author"`: `"Mika"` → `"[APP_NAME]"`
- `"name"`: Translate from Chinese `"提示词体检"` → `"Prompt Health Check"`
- All 8 tool descriptions: Translate Chinese → English
- All 3 skill display names: Translate Chinese → English

**[ ] T-30** Rename plugin `mika.translate`:
```bash
git mv plugins/mika.translate plugins/[app].translate
```
Edit `manifest.json`:
- `"id"`: `"mika.translate"` → `"[app].translate"`
- `"author"`: `"Mika"` → `"[APP_NAME]"`
- `"name"`: Update from Chinese if still Chinese
- Verify all tool descriptions are in English

### 1H — Companion Programs

**[ ] T-31** Rename companion directories:
```bash
git mv companions/mika companions/[app]
git mv companions/mika-feishu companions/[app]-feishu
```
- Update any internal Python imports or config references in `companions/[app]/`
- Update `companions/[app]-feishu/README.md` references

**[ ] T-32** Update `companions/relay/go.mod`:
- Module path: update from `github.com/wangzan101/mika/relay` → new module path
- Update all internal Go import paths accordingly
- Verify Go build still works: `go build ./...` from `companions/relay/`

**[ ] T-33** Update CI workflow files in `.github/workflows/`:
- Rename `mika-test-apk.yml` → `[app]-test-apk.yml`
- All workflows: update companion path references (`mika/`, `mika-feishu/`)
- Update any `applicationId` hardcoded in test/CI scripts
- Update `feishu-connector.yml` companion references

### 1I — Persona & System Prompts

**[ ] T-34** Update `core/src/main/resources/prompts/persona/renamed.md`:
- Replace: `"Mika is the name of the app you run in. Wherever these instructions, tool descriptions or the interface say Mika, they mean this app"`
- With: `"[APP_NAME] is the name of the app you run in. Wherever these instructions, tool descriptions or the interface say [APP_NAME], they mean this app"`

**[ ] T-35** Audit all `.md` files in `core/src/main/resources/prompts/` for hardcoded "Mika":
```bash
grep -rn "Mika" core/src/main/resources/prompts/ --include="*.md"
```
- Replace all app-name references

### 1J — Hardcoded "Mika" in Kotlin Source

**[ ] T-36** Find and replace all Kotlin files with hardcoded "Mika" string:
```bash
grep -rn '"Mika"' app/src/main/java/ --include="*.kt"
grep -rn '"Mika"' core/src/main/kotlin/ --include="*.kt"
```
- In Compose UI: replace with `stringResource(R.string.app_name)`
- In non-UI code: replace with a constant `AppIdentity.NAME` (define once in core)

**CHECKPOINT-1**:
```bash
grep -rn "wangzan101" . --include="*.kt" --include="*.kts" --include="*.xml" --include="*.md" --include="*.json" --include="*.go" --include="*.py"
# Must return 0 hits (or only inside docs/zh/ archive)
grep -rn '"Mika"\|mika_\|configure-mika\|com\.mika\.' . --include="*.kt" --include="*.kts" --include="*.xml" --include="*.md" --include="*.json"
# Must return 0 hits (outside locale translations and docs/zh/)
./gradlew assembleDebug
# Must compile cleanly. Install on device: app shows new name.
```

---

## PHASE 2 — Chinese/CJK Cleanup

### 2A — Build Script Comments

**[ ] T-40** `settings.gradle.kts` — translate 2 Chinese comment blocks:
- Lines 5–6: `// GCS mirror: fallback for GitHub Actions rate-limits on Maven Central`
- Lines 15–16: Same translation (second occurrence)

**[ ] T-41** `app/build.gradle.kts` — translate ~15 Chinese comment blocks:
- Key ones: packaging/ABI explanation, sandbox note, signing instructions, build type rationale
- If a comment is fully redundant with the code — remove it
- If it explains non-obvious behavior (ABI split logic, xz compression, devInstall variant) — translate faithfully

**[ ] T-42** `core/build.gradle.kts` — translate ~20 Chinese comment blocks:
- Key ones: protobuf setup, testFixtures explanation, knowledge index generation, readme generation

**[ ] T-43** `app/src/main/AndroidManifest.xml` — translate Chinese comments:
- Line 223: `<!-- 通知里接管按钮的落点... -->` → `<!-- Takeover button target: launching Activity collapses the notification shade -->`
- Any other Chinese comments in the manifest

### 2B — Kotlin Source Code Comments (Largest Surface — ~180 files)

**[ ] T-44** Generate full list of Kotlin files with Chinese:
```bash
grep -rl "[^\x00-\x7F]" app/src/main/java/ core/src/main/kotlin/ --include="*.kt" > chinese_in_kotlin.txt
wc -l chinese_in_kotlin.txt  # Expect ~180
```

**[ ] T-45** Batch-process core module Chinese KDoc comments (~100 files):
Priority order (most critical agent logic first):
1. `AgentLoop.kt` — agent loop invariants, tool dispatch strategy
2. `OpenAiCompatModel.kt` — model request/response handling
3. `StopSummary.kt` — stop/summary decision logic
4. `BuiltinShellEngine.kt` — shell engine design
5. `SandboxTools.kt` — tool category behavior
6. `MemoryRequests.kt` — memory extraction logic
7. `IrreversibleDetector.kt` — safety gate logic
8. Remaining core files in batches of 10

For each file:
- Read Chinese comment → understand what it says
- Write English equivalent with same meaning and nuance
- Delete: obvious noise comments (`// 开始` = "begin"), code mirroring comments
- Translate: design decisions, invariants, edge-case explanations, known bugs

**[ ] T-46** Batch-process app module Chinese KDoc comments (~80 files):
Priority order:
1. `TaskService.kt` — task lifecycle rationale
2. `TaskRun.kt` — execution flow
3. `[APP_NAME]App.kt` (formerly MikaApp.kt) — startup sequence
4. `ShellService.kt` — shell service design
5. `MainActivity.kt` — navigation/intent routing
6. `PhoneServices.kt` — phone capability setup
7. Remaining app files in batches of 10

**[ ] T-47** Fix hardcoded Chinese strings in production logic:
- `settings/AllowanceRoute.kt` lines 41–44: replace Chinese provider names:
  - `"火山方舟"` → `"Volcengine Ark"`
  - `"火山方舟 Coding Plan"` → `"Volcengine Ark Coding Plan"`
  - `"火山方舟 Agent Plan"` → `"Volcengine Ark Agent Plan"`
- These drive `when` match → console URL routing. Ensure English IDs match actual provider strings returned elsewhere in code.

### 2C — Plugin Manifests (Partly Done in Phase 1)

**[ ] T-48** `plugins/com.[app].purge-lite/manifest.json`:
- Translate all 8 tool descriptions from Chinese → English
- Translate 3 skill display names from Chinese → English

**[ ] T-49** `plugins/[app].translate/manifest.json`:
- Verify no remaining Chinese text; already mostly English

### 2D — Knowledge Base Strategy

**[ ] T-50** Decide: what to do with 22 CN-app knowledge bases + 17 CN-site knowledge bases?
- **Recommended**: Keep them as-is — they're structured tool data for CN users, not UI strings
- Move to `core/src/main/resources/knowledge/cn/apps/` and `knowledge/cn/sites/` to make CN-specific nature explicit in the directory tree
- Update any loading code that references the old paths

**[ ] T-51** Translate English-visible description fields in CN knowledge manifests:
- If a knowledge manifest has an English `description` field containing Chinese text, translate it
- Internal Chinese content (CN app action names, field labels) can stay — it's tool data

### 2E — Docs Strategy

**[ ] T-52** Flatten docs to English-primary:
- `docs/*.md` files that are Chinese-primary → move to `docs/zh/*.md`
- `docs/*.en.md` → rename to `docs/*.md` (remove `.en` suffix — English is now canonical)
- Update cross-references between docs
- Update any CI workflow that references specific doc paths

### 2F — CN-Specific Service Endpoints Audit

**[ ] T-53** Verify CN endpoints are NOT defaults for new installs:
- Check `voice/model/VoiceVendors.kt` — confirm international (OpenAI, etc.) listed first
- Check `ProviderAllowance.kt` — confirm Moonshot CN not set as default allowance provider
- Check `BailianProtocol.kt` — Beijing region shouldn't auto-select if user is outside CN
- Document all CN endpoints in `docs/regional-providers.md`

**CHECKPOINT-2**:
```bash
grep -Prn "[^\x00-\x7F]" --include="*.kt" --include="*.kts" app/src/ core/src/
# Must return 0 hits (zero CJK in Kotlin source)
grep -Prn "[^\x00-\x7F]" app/build.gradle.kts settings.gradle.kts core/build.gradle.kts
# Must return 0 hits
./gradlew assembleDebug
# Must compile cleanly
```

---

## PHASE 3 — i18n: English-First, Extensible

### 3A — Enable Lint Enforcement

**[ ] T-60** Enable `HardcodedText` lint rule in `app/lint.xml`:
```xml
<issue id="HardcodedText" severity="error" />
```

**[ ] T-61** Run lint to get baseline of violations:
```bash
./gradlew :app:lint
# Review app/build/reports/lint-results.html
# Count HardcodedText violations (expect 200+)
```

**[ ] T-62** Freeze current violations in baseline so CI only catches new ones:
```bash
./gradlew :app:updateLintBaseline
```

### 3B — String Extraction by Screen (Priority Order)

For each file: use Android Studio's "Extract String Resource" refactor, or manually add key to `strings.xml` and replace `Text("…")` with `stringResource(R.string.key)`.

**[ ] T-63** `settings/ui/SettingsScreen.kt` (924 lines):
- Extract all section titles, description text, toggle labels, hint text
- Expected: 50–80 new string keys

**[ ] T-64** All 33 settings sub-files (batch by category):
- `CallSettingsScreen.kt`, `VoiceSettings.kt`, `TelegramSettings.kt`, `DiscordSettings.kt`, `SlackSettings.kt`, `WechatSettings.kt`, `McpSettings.kt`, `MemorySettings.kt`, `BackupScreen.kt`, `DeveloperSettings.kt`, etc.
- Expected: 150–200 new string keys total

**[ ] T-65** `chat/ui/ChatScreen.kt` (1002 lines):
- Input hint text, placeholder messages, action labels, error text
- Expected: 20–30 new string keys

**[ ] T-66** `voice/ui/VoiceCatalogScreen.kt` (939 lines):
- Provider names, model descriptions, setup instructions, hint text
- Expected: 40–60 new string keys

**[ ] T-67** `proactive/ProactiveLearnScreen.kt` (914 lines):
- Feature descriptions, trigger labels, schedule labels, empty state text

**[ ] T-68** `calls/ui/CallSettingsScreen.kt` (903 lines):
- Call feature copy, permission explanations, status labels

**[ ] T-69** Remaining confirmed + lint-discovered files:
- `mcp/ui/McpScreen.kt`, `chat/ui/ChatDrawer.kt`, `about/ui/AboutScreen.kt`
- `task/ui/RunTraceSection.kt`, `calls/ui/CallHistorySection.kt`
- `personal/ui/PersonalAgentScreen.kt`, `skills/ui/SkillMarketScreen.kt`
- `miniapp/ui/MiniAppMarketScreen.kt`, `browser/ui/BrowserPageAsk.kt`
- `files/ui/DeviceFileBrowser.kt`, `files/ui/FileLibraryScreen.kt`
- All remaining lint-flagged files

### 3C — Update Locale Files for New Keys

**[ ] T-70** For every new key added to `values/strings.xml`:
- Add to all 12 locale `strings.xml` files:
  - `values-ar/`, `values-es/`, `values-fa/`, `values-in/`, `values-ja/`, `values-ko/`, `values-pt/`, `values-ru/`, `values-tr/`, `values-vi/`, `values-zh/`, `values-b+zh+Hant/`
- Placeholder format for locales not yet translated:
  ```xml
  <!-- TODO: translate -->
  <string name="key">English default</string>
  ```
- For `values-zh/` and `values-b+zh+Hant/`: translate immediately (highest-priority locales)

**[ ] T-71** Write/run locale key parity check script:
```python
# tools/check-locale-keys.py
# Reads values/strings.xml as reference, checks all locale dirs have same keys
# Reports: missing keys, extra keys, untranslated placeholders count
```
- Run after each batch of string extractions

### 3D — Lint Cleanup

**[ ] T-72** After extracting all strings, re-run lint:
```bash
./gradlew :app:lint
```
- Fix any remaining `HardcodedText` violations (should approach 0)
- Regenerate baseline with only non-extractable strings (developer-only log messages, etc.)

**CHECKPOINT-3**:
```bash
./gradlew :app:lint | grep -c HardcodedText
# Should be 0 (or near 0 — only system/log strings excluded)
./gradlew assembleDebug
# Must compile cleanly
# Check: values-zh/ has same key count as values/ (run T-71 script)
```

---

## PHASE 4 — Code Modularization

### 4A — Navigation Foundation (Do First — Others Depend On It)

**[ ] T-80** Create `app/src/main/java/[APP_PACKAGE]/ui/AppRoute.kt`:
- Sealed class `AppRoute` with all top-level navigation destinations
- Reference and unify existing navigation in `Navigation.kt` and `MainActivity.kt`

**[ ] T-81** Extract `AppNavGraph.kt` from `MainActivity.kt`:
- Move NavHost definition and all screen navigation composables out of MainActivity
- Leave MainActivity as a thin Compose host + system integration point (setContent, permission callbacks)
- Target: `MainActivity.kt` under 300 lines

**[ ] T-82** Finalize `SettingsNavGraph.kt`:
- Current `SettingsNavigation.kt` has the enum + parent/depth logic (good foundation)
- Ensure clean separation: enum defines structure, NavGraph file handles animation + transitions
- Replace the custom `SettingsPage.depth()` animation logic with proper NavHost transitions

### 4B — App Module File Splits (Biggest Impact First)

**[ ] T-83** Split `SettingsScreen.kt` (924 lines):
- Extract each of the 34 settings sections into `settings/ui/[SectionName]Section.kt`
- `SettingsScreen.kt` becomes a navigation host + section menu only
- Target: `SettingsScreen.kt` under 150 lines

**[ ] T-84** Split `ChatScreen.kt` (1002 lines):
- Extract `ChatInputBar.kt` (input area + attachment + voice button + send)
- Extract `MessageList.kt` (scrollable lazy column of message items + scroll-to-bottom FAB)
- Extract `ChatTopBar.kt` (title + drawer button + action menu)
- `ChatScreen.kt` stays as the composition root wiring them together
- Target: `ChatScreen.kt` under 200 lines

**[ ] T-85** Split `ConversationStore.kt` (1005 lines):
- Extract `MessageStore.kt` (message CRUD, search, export)
- Extract `ConversationPersistence.kt` (database interactions, serialization)
- `ConversationStore.kt` holds live observable state only (ViewModel-like)
- Target: each file under 300 lines

**[ ] T-86** Split `[APP_NAME]App.kt` (883 lines, formerly MikaApp.kt):
- Extract `AppServiceInit.kt` (service startup sequences, ordered initialization)
- Extract `AppCompanionSetup.kt` (companion/channel registration)
- Target: `[APP_NAME]App.kt` under 200 lines

**[ ] T-87** Split `VoiceCatalogScreen.kt` (939 lines):
- Extract `VoiceProviderCard.kt` (single provider entry composable)
- Extract `VoiceModelPicker.kt` (model selection within a provider)
- Extract `VoiceSetupSheet.kt` (credential/setup bottom sheet)

**[ ] T-88** Verify `SettingsSubPages.kt` correctly delegates to per-section files from T-83:
- Remove any duplicated logic
- Ensure T-83 and T-88 don't overlap

**[ ] T-89** Address remaining top-25 monolithic files (batch, test after each):
- `ShellCallAudio.kt` (981L): extract audio pipeline from call orchestration
- `RegionCaptureOverlay.kt` (940L): extract canvas drawing → `RegionOverlayCanvas.kt`, gesture logic → `RegionGestureHandler.kt`
- `ProactiveLearnScreen.kt` (914L): extract rule list, trigger picker, schedule config
- `UserBrowser.kt` (903L): extract WebView wrapper, download handler, auth flow
- `CallSettingsScreen.kt` (903L): delegate to section composables
- `WebScreen.kt` (896L): extract toolbar, tab bar, progress indicator
- `AndroidSelfCheck.kt` (867L): extract check categories
- `RegionEdit.kt` (831L): split by editing mode
- `TaskRun.kt` (830L): extract run stages
- `VoiceCallPage.kt` (820L): extract overlay, controls, transcript list
- `DeviceFileBrowser.kt` (817L): extract file item composable, toolbar
- `VolcRealtimeClient.kt` (810L): extract audio session state machine
- `PhoneSetupScreen.kt` (809L): delegate to section composables

### 4C — Core Module File Splits

**[ ] T-90** Split `AgentLoop.kt` (909 lines):
- Extract `ToolDispatcher.kt` — routes tool calls to their implementations
- Extract `TurnBuilder.kt` — builds model request from conversation state + history
- `AgentLoop.kt` keeps the control flow only (loop, retry, stop detection)
- Target: each file under 300 lines

**[ ] T-91** Split `SandboxTools.kt` (763 lines):
- Extract by tool category: `SandboxFileTools.kt`, `SandboxNetworkTools.kt`, `SandboxProcessTools.kt`

**[ ] T-92** Split `BuiltinShellEngine.kt` (787 lines):
- Extract command router, output formatting, pipe management into separate files

**CHECKPOINT-4**:
```bash
./gradlew assembleDebug
./gradlew :core:test
./gradlew :app:testDebugUnitTest
# No file over 400 lines (or document exceptions with reason)
# Check key files:
# MainActivity.kt < 350 lines
# ChatScreen.kt < 250 lines
# SettingsScreen.kt < 200 lines
# AgentLoop.kt < 300 lines
```

---

## PHASE 5 — UI/UX & Settings Overhaul

### 5A — Settings Hierarchy Redesign

**[ ] T-100** Document new settings structure (8 top-level sections):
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

**[ ] T-101** Remap existing 34 `SettingsPage` enum values to new hierarchy:
Current 34 values to remap:
`Home, Advanced, AppAccess, SmsLogin, PhoneOps, Calls, MessagingChannels, Wechat, Telegram, Discord, Slack, DuringWork, AppPace, Capsule, CapsuleEntries, Language, Notifications, Recommendations, Checklists, Workflows, Sandbox, Plugins, EnvVars, Recovery, SelfCheck, ComputerAccess, McpServers, Root, Developer, DeviceDirectories, RunStats, Proactive, Backup, Pause`

Mapping:
- Assistant: `Language, Recommendations, Checklists, Workflows, Proactive, DuringWork, AppPace`
- AI Models: existing model screens
- Channels: `MessagingChannels, Wechat, Telegram, Discord, Slack`
- Device: `AppAccess, SmsLogin, PhoneOps, Calls, ComputerAccess, DeviceDirectories`
- Capsule: `Capsule, CapsuleEntries`
- Backup: `Backup`
- Privacy: `EnvVars, Plugins`
- Developer: `Sandbox, McpServers, Root, Developer, Recovery, SelfCheck, RunStats, Pause, Advanced`

**[ ] T-102** Implement new `SettingsScreen.kt` home — 8 icon cards:
- Use Material 3 `ElevatedCard` with icon, title, and subtitle for each section
- Each card navigates to its section screen
- Cards laid out in a `LazyColumn` with consistent padding
- Title bar: "[APP_NAME] Settings" with optional search icon

**[ ] T-103** Create 8 section screens:
- `AssistantSettingsScreen.kt` — groups Identity/Persona, Memory, Proactive, Conversation
- `ModelsSettingsScreen.kt` — groups all model selection screens
- `ChannelsSettingsScreen.kt` — groups Telegram/Discord/Slack | WeChat/Feishu (CN subsection)
- `DeviceSettingsScreen.kt` — groups accessibility, calls, shell/ADB
- `CapsuleSettingsScreen.kt` — groups Dynamic Island + Dock (already exists, wire in)
- `BackupSettingsScreen.kt` — groups backup/relay/export
- `PrivacySettingsScreen.kt` — groups allowances, credentials, env vars
- `DeveloperSettingsScreen.kt` — groups MCP, routes, root, debug, recovery

**[ ] T-104** Add CN-specific grouping in Channels section:
- WeChat and Feishu under a "China" subsection header with note: "Primarily used in mainland China"
- All functionality intact — just clearer labelling

**[ ] T-105** Add regional provider note in Models › Voice Input:
- International providers (Whisper/OpenAI, etc.) listed first under "Speech providers"
- Volcengine / Doubao and Alibaba Bailian listed second under "Regional providers (China)"

### 5B — Navigation Polish

**[ ] T-106** Implement predictive back gesture (Android 14+):
- Use `BackHandler` + predictive back animations in Compose
- Ensure all settings screens animate back cleanly
- Test with gesture navigation on Android 14 device

**[ ] T-107** Enforce consistent scaffold pattern across all screens:
- Every screen: `Scaffold { TopAppBar(title, navigationIcon=BackButton, actions) + content }`
- Eliminate ad-hoc title bars and inconsistent back navigation
- Review all 1,073 app Kotlin files for screens missing `TopAppBar`

**[ ] T-108** Review `AdaptiveChatNavigation.kt` for tablet/foldable:
- Side-by-side pane layout must work with new navigation structure
- Verify settings panel works in two-pane adaptive layout

### 5C — Capsule Feature Integration (Your dev-preview Features)

**[ ] T-109** Wire Dynamic Island capsule into new settings hierarchy:
- Settings entry in `CapsuleSettingsScreen.kt` → Dynamic Island config page
- Verify animation on devices that support the capsule

**[ ] T-110** Verify floating glass dock works end-to-end:
- Test dock with 1 shortcut, 2, 3, 4 shortcuts configured
- Settings link in dock navigates to new Settings home (T-102)
- Verify theme alpha tokens preserved (your existing fix commit)

**[ ] T-111** Capsule Settings UX polish:
- Confirm all remaining "Mika" strings in capsule UI replaced with `stringResource(R.string.app_name)`
- Test capsule in both light + dark mode

### 5D — General UX Improvements

**[ ] T-112** Chat screen UX audit (after T-84 split):
- Message list scroll behavior: auto-scroll on new message, stay-put when user scrolls up
- Input bar: proper keyboard inset avoidance, smooth expand/collapse
- Drawer gesture: feel review vs. standard Material drawer

**[ ] T-113** Voice/call screens audit:
- `VoiceCatalogScreen.kt` after split (T-87): provider list readable, setup flows clear
- `VoiceCallPage.kt`: Markdown rendering in answer bubble (your feature) — verify working

**[ ] T-114** Add empty states and first-launch onboarding:
- Settings home first-open: show API key setup prompt if no model configured
- Chat screen first-open: show "Welcome — set up your AI model in Settings" empty state
- Settings sections: show empty state if no items configured yet (e.g., no MCP servers)

**CHECKPOINT-5**: Device testing:
- Full smoke test on a physical Android device
- Settings: navigate to every section, verify all entries present, back navigation clean
- Chat: send a message, receive response, voice input works, capsule appears
- Locale switch: change phone language, verify app strings update correctly
- Tablet (if available): side-by-side adaptive layout

---

## PHASE 6 — Final Verification

**[ ] T-120** Complete rebrand audit:
```bash
grep -rni "wangzan101\|mika_\|\"mika\"\|/mika\|\.mika" \
  --include="*.kt" --include="*.kts" --include="*.xml" \
  --include="*.md" --include="*.json" --include="*.go" --include="*.py" \
  --exclude-dir=".git" --exclude-dir="docs/zh" --exclude-dir="values-zh" --exclude-dir="values-b+zh+Hant" \
  .
# Target: 0 hits
```

**[ ] T-121** CJK audit:
```bash
grep -Prn "[^\x00-\x7F]" --include="*.kt" --include="*.kts" app/src/ core/src/
# Target: 0 hits
```

**[ ] T-122** i18n completeness check:
```bash
python3 tools/check-locale-keys.py
# All locale files have matching key sets
# No untranslated `<!-- TODO -->` in zh / zh-Hant (priority locales)
```

**[ ] T-123** Build all variants:
```bash
./gradlew assembleDebug assembleRelease
./gradlew assemblePerf
# All must succeed
```

**[ ] T-124** Run full test suite:
```bash
./gradlew :core:test
./gradlew :app:testDebugUnitTest
# Connected (device required):
./gradlew :app:connectedDebugAndroidTest
```

**[ ] T-125** Lint clean:
```bash
./gradlew :app:lint
# 0 new violations since baseline
```

**[ ] T-126** Verify all 12 locale translations on device:
- Switch to: Arabic, Spanish, Persian, Indonesian, Japanese, Korean, Portuguese, Russian, Turkish, Vietnamese, Chinese (Simplified), Chinese (Traditional)
- In each: open app, check Settings home, check chat screen, check notifications
- Verify no raw string key names visible (would mean untranslated key with no default)

**[ ] T-127** Tag the release:
```bash
git tag v1.0.0-[app-name]
git push origin rebrand/[app-name]
git push origin v1.0.0-[app-name]
```

**[ ] T-128** (Optional) PR: `rebrand/[app-name]` → `main` documenting all changes.

---

## PHASE 7 — New Features & Enhancements

### 7A — Architecture Modernization

**[ ] T-130** Add Hilt dependency injection:
- Add to `app/build.gradle.kts`: `alias(libs.plugins.hilt.android)`
- Add to `libs.versions.toml`: Hilt version + KSP processor
- Annotate `[APP_NAME]App.kt` with `@HiltAndroidApp`
- Create `di/CoreModule.kt`, `di/RepositoryModule.kt`
- Migrate top-priority screens first: Chat, Settings, Voice

**[ ] T-131** ViewModel per screen:
- Create `ChatViewModel.kt` (wraps `ConversationStore`, exposes `StateFlow<ChatUiState>`)
- Create `SettingsViewModel.kt` (settings read/write, model selection state)
- Create `VoiceCatalogViewModel.kt` (provider list, setup flow state)
- Each screen collects state via `collectAsStateWithLifecycle()`

**[ ] T-132** Kotlin Flow standardization:
- Audit for `LiveData` usages → migrate to `StateFlow`
- Audit for callback-based patterns in `:app` → migrate to `Flow`
- Audit `collectAsState()` → replace with `collectAsStateWithLifecycle()` throughout

**[ ] T-133** Proper Gradle feature modules (do AFTER app is clean):
- Plan: `:feature:chat`, `:feature:settings`, `:feature:voice`, `:feature:calls`, `:feature:capsule`
- Each feature module: depends on `:core`, exposes only its public API
- `:app` becomes a thin shell depending on feature modules
- Benefit: only changed modules recompile, build times drop significantly

### 7B — Visual & UX Enhancements

**[ ] T-140** Material You — Dynamic Color (Android 12+):
- In `[APP_NAME]App.kt`: add `DynamicColors.applyToActivitiesIfAvailable(this)`
- In `Theme.kt`: use `dynamicColorScheme(context)` when available, static palette fallback for < Android 12
- Test: change wallpaper, restart app, verify color scheme adapts

**[ ] T-141** Spring-physics animations throughout:
- Replace linear/tween animations with spring specs: `spring(dampingRatio = Spring.DampingRatioMediumBouncy)`
- Priority: chat message appear/disappear, settings section reveal, capsule expand/collapse
- Audit all `AnimatedVisibility` and `AnimatedContent` for stiff transitions

**[ ] T-142** Edge-to-edge + window insets:
- Ensure `WindowCompat.setDecorFitsSystemWindows(window, false)` in `MainActivity.kt`
- All screens use `WindowInsets.systemBars`, `WindowInsets.ime` correctly
- Priority: chat input bar (keyboard avoidance), capsule overlay (status bar), voice call screen

**[ ] T-143** Typography scale audit:
- Map all text usages to Material 3 type scale: `displaySmall`, `titleLarge`, `bodyLarge`, `labelMedium`
- Remove any hardcoded `fontSize = X.sp` and use `MaterialTheme.typography.*` instead
- Ensure heading hierarchy is consistent across all screens

**[ ] T-144** Dark mode polish:
- Audit `values-night/` color overrides
- Find any hardcoded colors (not `@color/` refs) that look wrong in dark theme
- Check capsule and overlay screens specifically in dark mode

### 7C — New User Experience Features

**[ ] T-150** First-launch onboarding flow:
- Create `OnboardingNavGraph.kt` triggered only on first install (flag in DataStore)
- 4 screens: Welcome → AI Model Setup (API key entry) → Permissions explainer → Ready
- Skippable with "Set up later" on each screen
- Key screen is model setup: app is useless without an API key — surface this immediately

**[ ] T-151** App shortcuts (long-press launcher icon):
- Static: "New Chat" (opens MainActivity with new conversation intent)
- Static: "Voice Mode" (opens directly to voice input)
- Dynamic: last 3 open conversations (update via `ShortcutManager.updateShortcuts()`)
- Implement in `AppServiceInit.kt` + `shortcuts.xml`

**[ ] T-152** Home screen widgets:
- Widget 1: "New Chat" launch button — Glance composable, 1×1
- Widget 2: Capsule/task status — shows current running task + quick stop button, Glance, 2×1
- Implement `AppWidgetProvider` subclass + Glance layout

**[ ] T-153** Share target (receive content from other apps):
- Register `ACTION_SEND` for text, images, files in `AndroidManifest.xml`
- When triggered: open chat with shared content pre-attached as message
- Handle in `MainActivity.kt` intent routing (or `DeepLinkHandler.kt` after T-81 split)

**[ ] T-154** In-app update check:
- On app start (once per 24h): check a GitHub Releases API endpoint for latest version
- Compare with `BuildConfig.VERSION_NAME`
- If newer: show non-intrusive chip/banner in Settings › About
- Tap → open GitHub releases page in browser (not Play Store)

**[ ] T-155** Quick reply notification actions:
- For Telegram/Discord/Slack incoming message notifications: add `RemoteInput` inline reply
- User types reply in notification shade; app sends via the channel
- For call-completed notifications: existing "View" action — verify it still works post-rebrand

### 7D — Power-User Features

**[ ] T-160** Biometric unlock for sensitive data:
- Use `BiometricPrompt` before showing API key credential screens
- Optional setting: "Require biometrics for sensitive settings" (off by default)
- Tie into `PrivacySettingsScreen.kt` from T-103

**[ ] T-161** Global search:
- Extend `SettingsSearchIndex.kt` to include: conversation titles, memory entries, tasks, skills
- Surface via `SearchBar` composable in the navigation drawer
- Result types: Conversation, Memory, Task, Settings page, Skill

**[ ] T-162** Conversation export enhancements:
- Add export formats: Markdown, PDF (via WebView print API), JSON
- Add "Export all conversations" bulk option in Backup settings
- Fix `ExportConversationDialog.kt` (751L) post-split

**[ ] T-163** Task history & analytics view:
- Summary: tasks completed this week/month, by type, success/fail rate
- Build on existing `UsageScreen.kt` and `RunTraceSection.kt`
- Simple bar chart via Compose Canvas (no external chart lib)

**[ ] T-164** MCP server discovery tab:
- In `McpScreen.kt`: add "Discover" tab with curated popular MCP servers
- JSON config: either bundled in assets or fetched from a URL you control
- 1-tap: copies server config into the MCP settings form

**[ ] T-165** External keyboard shortcuts:
- `Ctrl+N` = new chat
- `Ctrl+/` = focus global search
- `Ctrl+,` = open settings
- `Ctrl+Enter` = send message
- Implement via `KeyEvent` in `MainActivity.kt` and compose `onKeyEvent` modifiers

### 7E — Performance

**[ ] T-170** Compose compiler metrics analysis:
```bash
./gradlew :app:assembleDebug \
  -Pandroidx.compose.compiler.plugins.kotlin.enableMetricsReport=true
# Review: app/build/compose_metrics/*.txt
# Fix top 10 non-skippable/unstable composables
```
Priority suspects: `MessageList` items, `SettingsScreen` rows, `VoiceProviderCard`

**[ ] T-171** Lazy loading for large lists:
- `ConversationStore.kt`: paginate conversation list with `Pager` (Jetpack Paging 3)
- Voice catalog: lazy-load provider entries
- File browser: `loadMore` trigger in `DeviceFileBrowser.kt`

**[ ] T-172** App startup optimization:
- Add Jetpack Startup `Initializer` for non-critical init
- Defer: MCP client init, skill index loading, companion setup
- Measure cold start time before/after: target < 300ms to first frame
- Candidates for deferral: anything in `AppServiceInit.kt` that isn't needed for first screen

**[ ] T-173** Memory leak audit:
- Use Android Studio Memory Profiler during 30-min chat session
- Check: bitmap leaks in capsule overlay, retained ViewModels after navigation pop, coroutine scope leaks
- Fix all identified leaks

### 7F — Quality & Testing

**[ ] T-180** CI/CD modernization (GitHub Actions):
- Separate parallel jobs: `lint` | `unit-tests` | `build-debug`
- Release job on tag: build signed APK + attach to GitHub Release automatically
- Matrix test: API 29 + API 35 emulators
- APK size budget: fail CI if APK grows > 5% unexpectedly
- Rename workflow files to match new app name

**[ ] T-181** Unit test coverage expansion:
- Core module: target 70%+ coverage
- Key gaps: `AgentLoop.kt` decision branches, `IrreversibleDetector.kt` edge cases, `MemoryRequests.kt` extraction logic
- Use `MockWebServer` (already a dependency) for model/provider HTTP tests

**[ ] T-182** Compose screenshot tests with Paparazzi:
- Add Paparazzi dependency to `app/build.gradle.kts`
- Cover: `SettingsScreen` home (T-102), `ChatScreen` with messages, all 8 settings sections
- Run in CI: catches visual regressions without a device

**[ ] T-183** Full TalkBack accessibility audit:
- Run TalkBack on every screen: verify all interactive elements have `contentDescription`
- Check color contrast (WCAG AA minimum: 4.5:1 for normal text, 3:1 for large)
- Test keyboard navigation: tab order makes sense, focus visible
- Use existing accessibility test infrastructure in `a11y/` as a model

---

## Quick Reference — Key File Locations

| What | Where |
|------|-------|
| App/module build config | `app/build.gradle.kts`, `core/build.gradle.kts`, `settings.gradle.kts` |
| Main Activity | `app/src/main/java/[PKG]/ui/MainActivity.kt` |
| App class | `app/src/main/java/[PKG]/MikaApp.kt` (renamed) |
| Settings navigation | `app/src/main/java/[PKG]/settings/ui/SettingsNavigation.kt` |
| All settings screens | `app/src/main/java/[PKG]/settings/ui/` |
| English strings | `app/src/main/res/values/strings.xml` |
| Tool strings (locale) | `app/src/main/res/values*/strings_tools.xml` |
| Launcher icon foreground | `app/src/main/res/drawable/[app]_launcher_foreground.xml` |
| Launcher art | `app/src/main/res/drawable-nodpi/[app]_launcher_art.png` |
| Colors | `app/src/main/res/values/colors_launcher.xml` |
| System prompts | `core/src/main/resources/prompts/system/` |
| Tool prompts | `core/src/main/resources/prompts/tools/` |
| Skill directory | `core/src/main/resources/skills/` |
| Companion CLI | `companions/[app]/` |
| Companion Feishu | `companions/[app]-feishu/` |
| Relay server | `companions/relay/` |
| Plugin manifests | `plugins/*/manifest.json` |
| CN knowledge bases | `core/src/main/resources/knowledge/` |
| CI workflows | `.github/workflows/` |
| Signing lineage | `app/signing/[app].lineage` |

---

## Task Count Summary

| Phase | Tasks | Focus |
|-------|-------|-------|
| 0 | T-01 to T-05 | Branch consolidation |
| 1 | T-10 to T-36 | Full rebrand (names/paths only) |
| 2 | T-40 to T-53 | Chinese/CJK cleanup |
| 3 | T-60 to T-72 | i18n string extraction |
| 4 | T-80 to T-92 | File splits, navigation |
| 5 | T-100 to T-114 | UI/UX overhaul |
| 6 | T-120 to T-128 | Verification & release |
| 7 | T-130 to T-183 | New features & enhancements |
| **Total** | **~128 tasks** | — |

---

*Generated December 2026 from deep architectural audit of Mika codebase.*
*Covers: 1,743 Kotlin files, 200+ prompt/skill files, 13 locale files, 70+ app packages, 74 monolithic files, 34 settings pages.*

---

## Appendix — Alternative Name Candidates

> Current name: **Tiro** (locked in). If the team votes to rename, here's the full shortlist. Renaming takes ~1 hour — `app_name` string + Android Studio package refactor.

| Name | Origin | Meaning | Why it works |
|------|--------|---------|--------------|
| **Tiro** ✅ | Latin | Cicero's secretary who invented shorthand to keep up with him. Also "recruit/beginner." | Best historical analogue for a personal AI. Real story to tell. |
| **Ezer** | Hebrew | "helper, aid" — the original companion word in Genesis | Deep meaning, unusual, not cringe |
| **Tandem** | Latin | "together at the same time, in coordination" | You and the AI working in tandem |
| **Deft** | Old English | "gentle, apt, skillful" | Clean English word as name. Exactly what a good assistant should be. |
| **Lore** | Old English | "accumulated knowledge, tradition, stories" | AI builds lore about you. Pop culture resonance. |
| **Faro** | Portuguese/Spanish | "lighthouse" | Guides you through things. Universal. |
| **Keen** | Old English | "sharp, eager, perceptive" | Understated. Works as a name. |
| **Helm** | Old English | "steering wheel of a ship" | You're at the helm, it steers for you. |
| **Crux** | Latin | "the essential/decisive point" | Cuts to the crux. Sharp feel. |
| **Opus** | Latin | "a work, a creation" | Your tasks are your opus. Has weight. |
| **Verve** | French/Latin | "energy, enthusiasm, vivacity" | What a great assistant embodies. |
| **Envoy** | French/Latin | "one sent on a mission, acting on behalf of another" | Literally the job description. |
| **Hone** | Old English | "to sharpen to its finest edge" | The AI hones your work. Unexpected as a name. |
| **Poise** | Latin via French | "calm, balanced readiness" | Collected and capable. |
| **Forge** | Old English | "where things are made and shaped" | Strong image. The AI forges your work. |
| **Faber** | Latin | "craftsman, maker, one who works with skill" | *Homo faber* — humans defined by making. The AI as maker. |
| **Veda** | Sanskrit | "knowledge, wisdom" — ancient Indian body of knowledge | Clean, short, universally meaningful |
| **Rove** | Scandinavian | "to wander, explore" | The AI browses and searches for you. |
| **Nix** | Latin/German | "nothing / water sprite" | Short, decisive, slightly edgy. |
| **Iter** | Latin | "journey, path, route" | The AI is your path through tasks. |
| **Lumen** | Latin | "light, illumination" | Clarity. Slightly startup-y but clean. |
