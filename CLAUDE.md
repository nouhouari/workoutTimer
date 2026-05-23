# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

`runner_workout` — a Flutter app for runners. The user authors workouts as `Workout → Block (with repeatCount) → Step (time / distance / free)`. At runtime, a 1-second timer walks the hierarchy while GPS (`geolocator`) and pedometer (`pedometer`) streams drive speed/distance/cadence displays, a Syncfusion radial gauge gives pace feedback, and `flutter_tts` announces each step. `flutter_background_service` + `flutter_local_notifications` keep the workout alive when backgrounded.

## Commands

```bash
flutter pub get                                  # fetch dependencies
dart run build_runner build --delete-conflicting-outputs   # regenerate Drift *.g.dart files
dart run flutter_launcher_icons:main             # regenerate launcher icons (assets/icon/icon.png)
dart run flutter_native_splash:create            # regenerate native splash (flutter_native_splash.yaml)
flutter run                                      # run on a connected device (needs GPS — prefer physical device)
flutter analyze                                  # static analysis (uses analysis_options.yaml → flutter_lints)
flutter test                                     # run all tests
flutter test test/widget_test.dart               # run a single test file
flutter test --name "<substring>"                # run a single test by name
flutter build apk --release                      # Android release build
flutter build ios --release                      # iOS release build (run on macOS)
```

Drift codegen must be re-run whenever `lib/database/schema.dart` or `lib/database/dao.dart` change — the `.g.dart` siblings are checked in and consumed via `part` directives.

## Architecture

### Layers

- **`lib/main.dart`** — instantiates `AppDatabase` (Drift singleton) and shares it via `Provider<AppDatabase>.value`. This is the *only* meaningful use of `provider`; screens otherwise use plain `setState` with `Future/StreamBuilder` against the DAO.
- **`lib/database/`** — Drift schema (`schema.dart`) + data access (`dao.dart`). All persistence flows through `WorkoutDao`. Generated files (`*.g.dart`) are committed.
- **Screens** (flat in `lib/`): `my_home_page.dart` (WorkoutListScreen) → `workout_detail.dart` → `workout_execution.dart`, with `add_workout.dart` as the editor. Navigation is imperative `Navigator.push(MaterialPageRoute(...))` — no router, no named-route table.
- **Sensor widgets**: `speed_widget.dart` (GPS → current/avg speed, distance, GPS-acquired indicator) and `step_widget.dart` (pedometer → total steps + steps/min). They own their own streams and lifecycle.
- **`lib/playable.dart`** — `Playable` interface (`start/stop/pause/resume/isPaused/isStopped`) and `PlayableGroup` composite. The execution screen aggregates sensor widgets + timer into one `PlayableGroup` so play/pause is coordinated across all sources. **When adding any new time-driven or sensor-driven component to the execution screen, implement `Playable` and register it with the group** — otherwise it will drift out of sync on pause/resume.
- **`lib/utils/`** — `workout_calculator.dart` (totals: duration, distance) and `format_util.dart` (display formatting). Reuse these rather than re-implementing pace/duration math.

### Data model (Drift / SQLite)

`Workout 1—* Block 1—* Step` is the authoring side. `WorkoutHistory 1—* IntervalHistory` is the execution side, capturing target vs actual `duration / distance / pace` per step. `IntervalHistory.stepId` is nullable (history survives deletion of the source step); `stepName` and `orderIndex` are denormalized for that reason — preserve this when adding history-related features.

`Step.stepType` is a `text` enum of `'time' | 'distance' | 'free'`. Validation lives at write sites — there is no DB-level check constraint.

`schemaVersion` is pinned at `1` in `schema.dart`. Any breaking change to a table requires bumping the version *and* writing a Drift migration (`MigrationStrategy`). Don't mutate columns silently.

### Platform integration

- **Permissions**: location + activity recognition are requested via `permission_handler`. The Android manifest and iOS Info.plist must stay aligned with the dependencies; check both when adding a new sensor.
- **Background**: `flutter_background_service` + `flutter_local_notifications` keep the timer running and visible when the app is backgrounded. `audio_session` is configured for playback + Bluetooth so TTS isn't ducked. These three cooperate — changing one without the others is a common source of "TTS goes silent when screen locks" / "timer pauses in background" bugs.
- **DB location**: `getApplicationSupportDirectory()` (not the default Documents directory) — see `schema.dart:67-76`. Don't switch without a migration plan; the file would move and existing users would appear to lose their workouts.

## Conventions

- Use `WorkoutDao` for all DB access. Don't hit the `AppDatabase` tables directly from screens.
- New screens go flat in `lib/` (current convention), not under `lib/screens/`.
- Reuse `utils/format_util.dart` for pace/duration formatting and `utils/workout_calculator.dart` for totals.
- The app targets physical devices for GPS — the emulator workflow is limited. State that explicitly when claiming a feature works.
