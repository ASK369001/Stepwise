# Stepwise: architecture, UX flow and data model

Stepwise is a free, offline-first Android app that teaches programming languages *visually* (step-through execution) and *practically* (a mobile editor with graded challenges). Every lesson is free. There are no accounts, ads, or paywalled content.

---

## 0. How the three tailoring choices were made

| Question | Choice in this starter | Why |
|---|---|---|
| **Execution backend** | **Hybrid**, routed per language by `RunnerRouter`:<br>1. **JavaScript** runs for real on-device in a throwaway `WebView`.<br>2. **Any language** can run in an opt-in **remote sandbox** (a self-hosted Piston-compatible API).<br>3. Otherwise the **offline step tracer** replays authored traces, and challenges are graded structurally. | The app stays 100% usable offline and free to host. JS is free to run on a phone. C++, Rust and Java need a compiler, so they go remote, and only if the user points the app at a sandbox. |
| **Content source** | **Versioned JSON packs**: two ship in the APK (Python, JavaScript); the rest download on demand from any static host (a GitHub repo works). | Content authors don't need app releases. Packs can be validated in CI (`PackSchemaTest`). An AI generator can emit the same schema later. |
| **Form factor** | **Adaptive**: `NavigationSuiteScaffold` gives a bottom bar on phones and a navigation rail on foldables and tablets. Lessons get a permanent Q&A side pane at Expanded width; the playground goes two-pane at Medium. | Phone-first, one-handed (primary actions in the bottom third), and it scales without separate layouts. |

---

## 1. Layers (Clean Architecture + MVVM)

```
┌──────────────────────────── ui ─────────────────────────────┐
│ Screens (Compose)  ←  ViewModels (StateFlow<UiState>)       │
│ catalog · lesson · playground · qa · progress · settings    │
│ shared: theme, code (editor/highlighter), visual (tracer)   │
└──────────────┬──────────────────────────────────────────────┘
               │ depends on interfaces only
┌──────────────▼──────────── domain (pure Kotlin) ────────────┐
│ model/        content + trace + progress models             │
│ repository/   CatalogRepository, ProgressRepository,        │
│               SettingsRepository, CodeExecutor, HelpEngine  │
│ logic/        Sm2Scheduler, StreakCalculator,               │
│               MasteryCalculator, ChallengeGrader,           │
│               ErrorMatcher, CurriculumTemplate, StudyTimer  │
└──────────────▲──────────────────────────────────────────────┘
               │ implements
┌──────────────┴──────────── data ────────────────────────────┐
│ pack/        PackSource (assets + filesDir + download)      │
│ local/       Room: progress, attempts, review cards,        │
│              sessions, bookmarks, notes                     │
│ repository/  *RepositoryImpl, DataStore settings            │
│ runner/      RunnerRouter → JsWebViewRunner | PistonRunner  │
│              | SimulatedRunner                              │
│ help/        LocalHelpEngine (offline Q&A)                  │
└─────────────────────────────────────────────────────────────┘
di/ (Hilt) binds data → domain interfaces.
```

**Rules of thumb**

* `domain` has no Android imports. It is unit-tested on the JVM (`app/src/test`).
* Content (lessons) and progress (user data) are stored separately. Content is immutable JSON; progress lives in Room. A pack update never migrates user data.
* ViewModels expose one `StateFlow<…UiState>`. Screens are stateless apart from ephemeral UI state (sheet open, menu open).
* Pack models carry `@Serializable`. That is a deliberate trade-off: kotlinx.serialization is pure Kotlin, and one model avoids a DTO→domain mapping layer for about 25 classes. Split them if the wire format and the domain ever diverge.

**Recommended module split once the app grows** (the packages already map 1:1):
`:core:model`, `:core:domain`, `:core:data`, `:core:designsystem`, `:feature:catalog`, `:feature:lesson`, `:feature:playground`, `:feature:qa`, `:feature:progress`.

---

## 2. Screen-by-screen UX flow

```
           ┌──────── Learn (catalog grid) ───────┐
           │ streak pill · "N to review" pill    │
           │ language cards (mastery bar)        │
           └──────┬──────────────────────────────┘
                  ▼
           Track (modules → lessons)  ──FAB──►  Playground (free)
           • 8-module spine, difficulty + minutes per lesson
           • not installed → greyed skeleton + "Download pack"
                  ▼
           Lesson ─────────────────────────────────────────────┐
           • prose / code / VISUAL TRACE / quiz / challenge    │
           • "Why did this happen?" on any trace step ────────►│ Q&A
           • Ask FAB (phone) ─► bottom sheet                   │ Ask · FAQ ·
           •   side pane (tablet, always visible)              │ Compare · Errors
           • Mark complete → Next lesson                       │
           • Notes                                             │
                  │ "Try it"                                   │
                  ▼                                            │
           Playground (challenge mode) ───── help icon ───────►┘
           • prompt + hints
           • editor: gutter, highlighting, auto-indent
           • symbol bar above the keyboard
           • Check answer → verdict + console + error explainer

Practice tab ─ all challenges by language (✓ when passed) + "open a playground" chips
Review tab   ─ flash cards due now (flip), Again/Hard/Good/Easy (badge = due count)
Progress tab ─ streak · active minutes · lessons, review CTA, 10-week heatmap,
               wavy mastery bars, accuracy rings, strengths / weak spots, recent activity
Settings     ─ System/Light/Dark/AMOLED · palette (Dynamic + 4 seeds) · daily goal ·
               remote runner URL
```

**One-handed ergonomics:** Play/Step controls, Run/Check, "Show answer" and the grading buttons all sit in the bottom third and are at least 48 dp. The symbol bar rides on `imePadding()` directly above the keyboard. The phone bottom bar hides on detail screens to give the editor full height; the rail stays on large screens.

---

## 3. The visual execution engine

* **Traces are snapshot-based.** Every `TraceFrame` holds the full visible state: line, narration, `why`, call stack (frames → variables), heap objects, recursion call tree, loop iteration, and cumulative output. Step-back, scrubbing and seeking cost nothing (no delta replay), and the renderer doesn't care where a trace came from (hand-authored, generated by a tracer, or returned by a runner).
* **Player:** `TracePlayerState` (play/pause, step ±1, seek via Slider, restart, 0.5×–2× speed). Autoplay is a `LaunchedEffect` keyed on `playing` and `speed`.
* **Renderers** (`ui/visual/TraceVisualizer.kt`):
  * Code pane with an **animated active-line bar** (expressive spatial spring).
  * **Call stack**: newest frame on top, "← running" marker, variable boxes in a `FlowRow`.
  * **Variable boxes**: the value slides in when it changes, the box pops with a spring (`Animatable`, damping 0.45), and the background tints via `motionScheme.defaultEffectsSpec()`.
  * **Heap + pointers**: each heap object gets a color, and every variable or cell that points to it uses the same color with `→ #id`. (Next step: draw real arrows with `onGloballyPositioned` plus a `Canvas` overlay.)
  * **Recursion tree**: Active / Waiting / Returned nodes with results (`⇒ 6`).
  * **Loop badge**: "iteration 2 of 3" with animated progress dots.
  * Output console.
* **Accessibility:** step narration is a polite live region, and variable boxes announce "name equals value".
* **Where traces come from (roadmap):** today they're authored in packs (generated by `tools/build_packs.py`-style scripts). Next, a **trace recorder** can produce them automatically: Python via `sys.settrace` in a sandbox, JS via an instrumented interpreter (e.g. a Babel transform injecting snapshot calls). Either can emit this exact schema.

---

## 4. Data models

### 4.1 Content pack (JSON, `schema: 1`)

```jsonc
// assets/catalog.json : one entry per language (grammar lets the playground highlight
// a language before any lessons exist for it)
{ "id": "python", "name": "Python", "tagline": "...", "accent": "#3776AB",
  "runtime": "Simulated | OnDevice | Remote", "remoteId": "python", "fileExtension": "py",
  "grammar": { "keywords": [...], "types": [...], "literals": [...], "lineComment": "#",
               "blockComment": ["/*","*/"], "strings": ["\"\"\"","\""], "indentAfter": [":"],
               "indentUnit": 4, "caseInsensitive": false },
  "bundledPack": "packs/python.json", "downloadUrl": "https://…/python.json",
  "sampleCode": "print('hi')" }

// packs/<id>.json
{ "schema": 1, "languageId": "python", "version": 1,
  "modules": [ { "id", "title", "category": "Syntax|Variables|ControlFlow|Functions|
                  DataStructures|Paradigms|Algorithms|Projects", "summary",
                 "lessons": [ { "id", "title", "difficulty", "minutes", "concepts": [...],
                   "blocks": [
                     { "type": "prose",     "text": "**bold** and `code`" },
                     { "type": "code",      "code": "...", "caption": "..." },
                     { "type": "visual",    "trace": { "code": "...", "frames": [TraceFrame…] } },
                     { "type": "quiz",      "question": { "id","prompt","options","answer","explanation","concept" } },
                     { "type": "challenge", "challenge": { "id","kind":"FillBlank|SpotBug|WriteCode",
                         "title","prompt","starterCode","solution","expectedOutput","buggyLine",
                         "checks":[regex…],"hints":[…],"explanation","concept" } } ] } ] } ],
  "help": { "faqs": [ {id,concept,question,answer} ],
            "comparisons": [ {id,left,right,rows:[{aspect,left,right}],verdict} ],
            "errors": [ {pattern(regex),title,meaning,fix} ] } }
```

`TraceFrame` = `{ line, note, why?, stack:[{function, locals:[{name,value,type,ref?}]}], heap:[{id,kind,cells:[{key,value,ref?}]}], callTree:[{id,label,parent?,state,result?}], loop?:{label,iteration,total?}, output, changed:[names] }`

**Adding a language** means one catalog entry plus one pack file. No code changes. `CurriculumTemplate.skeleton(meta)` gives the 8-module spine to start from (and is what a not-yet-downloaded track previews).

### 4.2 Local database (Room, `stepwise.db` v1)

| Table | Key | Purpose |
|---|---|---|
| `lesson_progress` | lessonId | completion timestamp (drives mastery and the streak) |
| `attempts` | autoId | every graded quiz / challenge / review answer: `itemId, type, languageId, concept, correct, timestamp` |
| `review_cards` | itemId | SM-2 state: `ease, intervalDays, repetitions, lapses, dueAt`, plus a **snapshot** of prompt and answer so cards survive pack edits |
| `study_sessions` | autoId | foreground time per screen visit (`StudyTimer`, lifecycle-aware) |
| `bookmarks`, `notes` | lessonId | user library |

Settings live in **DataStore Preferences** (theme, palette, daily goal, runner URL).

### 4.3 Derived metrics (pure functions in `domain/logic`)

* **Mastery per language** = `0.6 × lessons done/total + 0.4 × practice accuracy × confidence`. Practice accuracy is **recency-weighted** (14-day half-life); `confidence = min(1, attempts/10)` stops one lucky answer from reading as mastery.
* **Concept strength** uses the same decayed accuracy, grouped by `(language, concept)`. A concept is a **strength** at ≥ 80% with ≥ 2 attempts and a **weak spot** below 60%.
* **Streak** counts consecutive study days. Today is in grace until midnight, so the streak doesn't drop just because you haven't studied yet today.
* **Review queue (SM-2 variant):** any miss enters the queue *due now*. Completing a lesson schedules its quiz items for *tomorrow*, so concepts resurface before they fade. Again brings a card back in 10 minutes; Hard/Good/Easy scale the interval (1 → 3/4 → interval × ease). A correct practice answer on a queued item counts as "Good".

---

## 5. Code execution

```
RunnerRouter.run(meta, source)
 ├─ meta.runtime == OnDevice && js   → JsWebViewRunner   (real, offline, 5 s timeout)
 ├─ remote enabled && meta.remoteId  → PistonRunner      (real, your sandbox)
 └─ else                              → SimulatedRunner   (trace replay / tracer notice)
RunResult.executed tells the grader whether output can be trusted.
```

* **JS sandbox:** a fresh `WebView` per run with no file or content access and no JS bridge. Code runs inside `new Function(src)` with `console.*` captured, and the WebView is destroyed afterwards. Limitation: async output (`setTimeout`, promises) isn't captured yet. To support it, await a sentinel promise before returning.
* **Remote:** standard Piston `/execute` payload. **Host your own** Piston or Judge0 behind rate limiting; public instances are restricted or whitelisted. Off by default, so the app never sends code anywhere unless the user opts in.
* **Grading** (`ChallengeGrader`): SpotBug compares the tapped line. With real execution, the grader compares `stdout` to `expectedOutput`. Offline, a normalized match against the solution passes, as does code that differs from the starter and satisfies every `checks` regex.
* **Next options for more on-device languages:** Python via Pyodide in the same WebView (about 10 MB, can be a downloadable "runtime pack") or Chaquopy; SQL via the platform's SQLite (an in-memory DB per run is easy and fully offline); HTML/CSS by rendering into the WebView.

---

## 6. Q&A and concept help

`HelpEngine` is an interface. `LocalHelpEngine` (offline) answers in this order:

1. If the text contains an error, the curated **error explainer** (regex patterns per pack) gives a meaning and a fix.
2. "Why…?" asked from a trace step returns that step's authored `why`.
3. Otherwise, the best **FAQ** by token overlap, boosted for the current lesson's concepts.
4. If nothing matches, the engine suggests related FAQs and the Compare tab.

The UI (`QaPanel`) is one composable used in a `ModalBottomSheet` on phones and a 400 dp side pane on tablets. Tabs: **Ask** (suggestion chips + free text), **FAQ** (expand; "Add to review" turns any FAQ into an SRS card), **Compare** (side-by-side tables such as `==` vs `is` or stack vs heap), and **Errors** (paste or auto-fill from the playground console).

**An AI engine fits behind the same interface:** implement `HelpEngine` against your LLM endpoint and pass the lesson concepts, current `TraceFrame`, code and error as context. Fall back to `LocalHelpEngine` offline. Keep it opt-in if you want "free" to also mean "no data leaves the phone".

---

## 7. Design system

* **Theme modes:** System / Light / Dark / **AMOLED** (true-black surfaces, accents unchanged, darker code canvas).
* **Color:** Material You **dynamic color** on Android 12+, or one of four seeded palettes (Ocean, Forest, Ember, Grape). `seededScheme()` derives containers and a tinted neutral surface ladder. For production tone mapping, swap in MaterialKolor or material-color-utilities without touching call sites.
* **M3 Expressive:** `MaterialExpressiveTheme(motionScheme = MotionScheme.expressive())`. Custom animations read `MaterialTheme.motionScheme.*Spec()` so they share the springs; also used: `LinearWavyProgressIndicator` (mastery) and `LoadingIndicator`.
* **Code surfaces:** monospace at 14/22 sp, `LineHeightStyle.Trim.None` so the gutter lines up exactly, light and dark syntax palettes tuned for contrast, and line tints for active, marked (spot-the-bug) and error lines.
* **Motion budget:** shared-axis-ish spring slides between destinations; springs on state changes (variable pops, line glide, card flip). Nothing loops forever, so it's calm for learning. `animateContentSize` covers stack push and pop.

---

## 8. Offline-first and optional sync

* First launch works with no network (bundled packs + Room).
* Downloaded packs are written atomically (download → parse → validate `languageId` → rename).
* **Optional sync (not built):** add `updatedAt` + `deletedAt` columns and an outbox table. Sync with `WorkManager` (unmetered, charging) to any backend, merging with last-writer-wins per row. Attempts are append-only, so they merge trivially, and review cards resolve by the latest `updatedAt`.

---

## 9. What's in this starter vs next steps

**Included and working end-to-end:** catalog, tracks and lessons from JSON; the visual tracer with all panels; playground with highlighting, auto-indent, auto-pairs, symbol bar and console; on-device JS execution; remote runner client; three challenge kinds with grading; quizzes; the Q&A sheet and pane with four tabs; progress dashboard; SRS review; streaks; active time; bookmarks; notes; themes and palettes; adaptive navigation.

**Not yet:** pointer arrows drawn as real lines (colors stand in for now); automatic trace recording; async JS output capture; pack integrity (add a SHA-256 in `catalog.json`); sync; localization; Compose UI tests and screenshot tests; a Baseline Profile.

**Verification status:** the bundled lesson content was checked by actually running every challenge solution and every trace program (outputs match), and the JS sandbox wrapper was exercised in Node. The Kotlin/Gradle project has **not been compiled** in the environment it was written in (no Android SDK or Maven access), so expect a short round of fixes on first build, most likely in library version pins or an experimental-API signature.
