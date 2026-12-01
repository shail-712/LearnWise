# LearnWise: Development Plan

> **Status: complete.** All phases are built, and the app builds and runs on macOS in Xcode on the iOS 17+ Simulator. Setup steps are in [README.md](README.md) and [DEMO.md](DEMO.md).

## 1. Problem Statement
Students waste time searching scattered platforms (YouTube, PDFs, MOOCs, LeetCode, blogs) for material that matches their **level** and **goal**. LearnWise takes a topic, a skill level, and an optional goal, and uses AI to return a **curated, grouped, level-appropriate** set of resources plus an ordered **learning roadmap**.

## 2. Objectives
1. Build a native iOS app in **SwiftUI** following **MVVM**.
2. Use the **Google Gemini API** (free tier) to generate structured recommendations.
3. Present resources grouped by type: Videos, PDFs, Courses, LeetCode, Notes.
4. Generate a step-by-step **learning roadmap**.
5. Persist **bookmarks**, **search history**, and **roadmaps** with **SwiftData**.
6. Provide an **offline fallback**, optionally powered by a **Core ML** topic classifier.

## 3. Scope

### MVP
- [x] Input screen: topic, skill level, optional goal
- [x] Gemini integration with structured JSON output
- [x] Results screen grouped by resource type
- [x] Open resources in the in-app Safari view
- [x] Bookmarks (add / remove / list)
- [x] Search history (list / re-run / delete)
- [x] Learning roadmap view + save
- [x] Loading / empty / error states

### Stretch
- [x] Offline catalog fallback
- [x] Core ML `TopicClassifier` support (uses the trained model when bundled, keyword rules otherwise)
- [x] YouTube Data API lookups for real video links (optional key)
- [x] Roadmap progress tracking (tick off steps)
- [x] Share a roadmap (`ShareLink`)

### Out of scope
- User accounts / cloud sync
- Backend server

---

## 4. Milestones

### Phase 0: Project Setup
- [x] `LearnWise.xcodeproj` with app, unit-test and UI-test targets (iOS 17, Swift 5 mode), generated with XcodeGen
- [x] App icon + accent color in `Assets.xcassets`
- [x] `Config/LearnWise.xcconfig` (committed) optionally includes `Secrets.xcconfig` (gitignored), so the project builds with or without a key

### Phase 1: Models and Persistence
- [x] `SkillLevel`, `ResourceType`, `LearningRequest`, `Resource`, `RoadmapStep`, `RecommendationResponse`
- [x] SwiftData `@Model`s: `BookmarkedResource`, `SearchHistoryItem`, `SavedRoadmap`
- [x] `PersistenceController` with an in-memory preview container + `ModelContext` helpers
- [x] `SampleData` for SwiftUI previews
- [x] `RecommendationDecodingTests`, `PersistenceTests`

### Phase 2: Home / Input UI
- [x] `LearnWiseApp` + `AppEnvironment` (Gemini → offline fallback → LinkResolver; `-UITestMockAI` uses sample data and an in-memory store)
- [x] `RootTabView` with 4 tabs: Discover, Saved, History, Settings
- [x] `HomeView`: topic `TextField`, segmented `SkillLevelPicker`, goal `TextField`, suggested topic chips
- [x] `LoadingView` with elapsed timer + Cancel, `ErrorStateView` with Retry
- [x] `HomeViewModel` with validation, `ViewState`, cancellation + `HomeViewModelTests`

### Phase 3: Gemini Integration
- [x] `AppConfig` reads the keys from the Info.plist
- [x] `PromptBuilder` (system prompt, user prompt, `responseSchema`)
- [x] `GeminiService` (`URLSession`, request/response DTOs, retry/backoff, error mapping)
- [x] `RecommendationEngine` (primary → fallback → resolver) + `RecommendationEngineTests`
- [x] Prompt tested against the live Gemini API

### Phase 4: Results and Link Resolution
- [x] `ResultsView` with sections per `ResourceType`, a filter chip bar, and `ResultsViewModel` + tests
- [x] `ResourceCard` (title, source, difficulty badge, duration, bookmark button with haptic)
- [x] `ResourceDetailView` (open/share/bookmark; says when a link is a search rather than a direct link)
- [x] `LinkResolver` with allow-lists and search fallbacks (+ optional `YouTubeService`) + `LinkResolverTests`
- [x] `SafariView` + `.opensLinksInApp()`: every http(s) link opens in an in-app sheet

### Phase 5: Bookmarks
- [x] Toggle bookmarks from `ResourceCard` and the detail screen (de-duplicated by `key`)
- [x] `BookmarksView` ("Saved" tab): grouped by topic, searchable, swipe-to-delete, Resources / Roadmaps segment

### Phase 6: Search History
- [x] Save a `SearchHistoryItem` (with cached JSON) after each successful search (duplicates replaced, max 50)
- [x] `HistoryView`: tap to reopen from cache (instant, no Gemini call), "Search Again" → Discover via `AppRouter`, swipe-to-delete, "Clear" with confirmation

### Phase 7: Learning Roadmap
- [x] `RoadmapView`: vertical timeline of `RoadmapStepRow`s with linked resources and total hours
- [x] "Save Roadmap" → `SavedRoadmap` (one per topic + level)
- [x] Checkboxes for completed steps + a progress bar
- [x] Share the roadmap as text (`ShareLink`)

### Phase 8: Offline + Core ML
> Free-tier Gemini can take 1.5–3 minutes and sometimes returns 503s, so offline mode keeps the app usable.
- [x] `resources_catalog.json` (20 topics, 141 resources; links validated)
- [x] `OfflineCatalogService` keyword matching + rule-based roadmap + `OfflineCatalogServiceTests`
- [x] `CreateML/topics_training.csv` (255 rows, ≥ 30 per label)
- [x] `TopicClassifier` (Core ML model or keyword rules) + `TopicClassifierTests`
- [x] Offline catalog wired in as the engine's fallback, with an offline banner in `ResultsView`

> Training `LearnWiseTopicClassifier.mlmodel` is optional: see [DEMO.md](DEMO.md), step 8, or [ARCHITECTURE.md](ARCHITECTURE.md) §6.2.

### Phase 9: Polish and Testing
- [x] System colors, Dynamic Type fonts, VoiceOver labels on icon buttons and roadmap steps
- [x] Haptics on bookmark and step completion (`.sensoryFeedback`)
- [x] `SettingsView` (key status, model, offline catalog + classifier status, clear data per type, about)
- [x] ~75 unit tests across Models, Services, ViewModels and Persistence
- [x] UI tests for the main flows (search, detail + bookmark, roadmap save, history) with `-UITestMockAI`

### Phase 10: Submission
- [x] README, ARCHITECTURE, PLAN and DEMO docs
- [x] Code on GitHub
- [ ] Screenshots in the README
- [ ] Demo video (screen recording from the simulator)
- [ ] Project report / PPT

---

## 5. How It Was Built

LearnWise was written on Windows and finished on a Mac:
- **Logic verified early:** the non-UI code (models, services, view models) was compiled with Swift 6 on Linux (Docker), and its unit tests were run there before any Mac was available.
- **Project generated:** `LearnWise.xcodeproj` was generated with XcodeGen, so no manual Xcode setup was needed.
- **Built and run on macOS:** the full app, including the SwiftUI screens and SwiftData storage, was built and run in Xcode on the iOS Simulator.

---

## 6. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Gemini returns fake or broken URLs | Bad user experience | `LinkResolver` allow-lists + search-link fallbacks; optional YouTube Data API |
| Free-tier rate limits (HTTP 429) | Requests fail during the demo | Backoff retry, cached history, offline catalog |
| Malformed JSON from the model | App crash / empty screen | `responseSchema` + `responseMimeType`, `do/catch` decoding → `AppError.decoding` |
| API key leaked on GitHub | Key abuse | xcconfig + `.gitignore`; regenerate the key if it leaks |
| Free-tier model name changes | 404 errors | Model name is configurable in `Secrets.xcconfig` |

---

## 7. Timeline (6 weeks)

| Week | Work |
|---|---|
| 1 | Phases 0–1: docs, models, Gemini prompt testing, catalog JSON |
| 2 | Phases 2–3: Home UI, Gemini service, engine |
| 3 | Phase 4: Results, link resolver, Safari view |
| 4 | Phases 5–7: Bookmarks, History, Roadmap |
| 5 | Phase 8: Offline + Core ML; full Mac build |
| 6 | Phases 9–10: polish, tests, docs, demo |

---

## 8. Deliverables
- Xcode project source (GitHub repo)
- `README.md`, `ARCHITECTURE.md`, `PLAN.md`, `DEMO.md`
- Demo video + screenshots
- Mini-project report and presentation
