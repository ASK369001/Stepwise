# Stepwise

Free Android app for learning any programming language visually (step-through execution of real code) and practically (a mobile editor with graded challenges).
Kotlin · Jetpack Compose · Material 3 Expressive · Hilt · Room · DataStore · kotlinx.serialization.

## Build

1. Open the folder in Android Studio (Narwhal or newer) with JDK 17+ and Android SDK 36.
2. Let Gradle sync. If a version pin is unavailable, run *Tools → AGP Upgrade Assistant* or bump `gradle/libs.versions.toml`.
   This repo has no Gradle wrapper; generate one with `gradle wrapper` or let Studio create it.
3. Run the `app` configuration. Unit tests: `./gradlew test`. They cover SM-2, streaks, mastery and grading, and decode every bundled pack.

## Where things are

| Path | What |
|---|---|
| `ARCHITECTURE.md` | Architecture, UX flow, data model, execution and Q&A design |
| `app/src/main/assets/catalog.json` | Language catalog with grammars for 11 tracks |
| `app/src/main/assets/packs/*.json` | Bundled lesson packs (Python, JavaScript) |
| `domain/` | Pure-Kotlin models, repository contracts, learning algorithms |
| `data/` | Room, DataStore, pack loading, code runners, offline help engine |
| `ui/visual/TraceVisualizer.kt` | Step-through execution view (stack, heap, recursion tree, loops) |
| `ui/code/` | Code editor, syntax highlighter, symbol bar, editing ops |
| `ui/qa/` | Q&A drawer: Ask, FAQ, Compare, Errors |
| `ui/progress/` | Dashboard and spaced-repetition review |

## Adding a language

Add an entry to `catalog.json` (with `grammar`, and `bundledPack` or `downloadUrl`) and drop a pack JSON next to it. See ARCHITECTURE.md §4. No code changes are needed.

## Running code

JavaScript runs on the device. To run any other language, self-host a Piston-compatible sandbox and enter its URL under Settings → Running code. Without one, lessons use the offline step tracer and challenges are graded structurally.
