# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Flutter app (`runner_workout`, pubspec name) for runners to build structured interval workouts and execute them with GPS-based pace/distance tracking, voice cues, and background notifications. Targets Android and iOS (Dart SDK `^3.5.3`).

## Common Commands

```bash
flutter pub get                       # Install dependencies
dart run build_runner build            # Regenerate drift code (schema.g.dart, dao.g.dart) after changing tables/DAO
dart run build_runner build --delete-conflicting-outputs   # Use when previous generated files are stale
dart run flutter_launcher_icons:main   # Regenerate launcher icons from assets/icon/icon.png
dart run flutter_native_splash:create  # Regenerate splash screen from assets/splash.png
flutter analyze                        # Lint (uses package:flutter_lints via analysis_options.yaml)
flutter test                           # Run widget tests
flutter test test/widget_test.dart -n "Counter increments smoke test"   # Run a single test by name
flutter run                            # Run on connected device (a physical device with GPS is required to exercise tracking)
flutter build apk / flutter build ios  # Release builds
```

Note: `test/widget_test.dart` is the Flutter-generated boilerplate (looks for a counter that doesn't exist in this app) and will fail. Treat it as a placeholder rather than a working baseline.

## Architecture

### Data model (drift / SQLite)

All persistence lives in `lib/database/`. `schema.dart` declares the tables; `schema.g.dart` and `dao.g.dart` are drift-generated — never edit them by hand, regenerate via `build_runner`.

- `Workout` → has many `Block` (ordered by `order`, with `repeatCount`) → has many `Step` (ordered by `order`; `orderIndex` is a separate "original position" field).
- `Step.stepType` is a string discriminator: `'time'` (use `durationSeconds` + `targetSpeed`), `'distance'` (use `targetDistance` + `targetSpeed`), or `'free'`. Calculations and UI branch on this string in several places (`workout_calculator.dart`, `workout_execution.dart`, `workout_detail.dart`) — keep them in sync if you add a type.
- `WorkoutHistory` and `IntervalHistory` tables are declared in the schema but have no DAO methods or UI yet — they're scaffolding for a future history feature.
- `AppDatabase` is provided once at the root via `Provider<AppDatabase>.value` in `main.dart`. Screens obtain it with `Provider.of<AppDatabase>(context, listen: false)` and wrap it in a fresh `WorkoutDao(db)` per screen (the DAO is stateless, so this is fine).
- `schemaVersion = 1`; no migrations exist yet. Bumping the version requires adding a `MigrationStrategy` in `AppDatabase`.

### Screen flow

`main.dart` → `WorkoutListScreen` (`my_home_page.dart`, list + swipe-to-clone / swipe-to-delete with undo) → `WorkoutDetailScreen` (`workout_detail.dart`, summary + edit button) → `AddWorkoutScreen` (`add_workout.dart`, create/edit form; same screen handles both via nullable `workout`/`blocks`/`steps` constructor args) → `WorkoutExecutionScreen` (`workout_execution.dart`, the runtime).

`AddWorkoutScreen._saveWorkout` does manual diffing against the previously loaded blocks/steps to issue create/update/delete calls — there is no `upsert` helper. If you change persistence in this screen, mirror the same delete-removed-then-create-or-update pattern for both `Block` and `Step`.

### Workout execution runtime (`workout_execution.dart`)

Single `Timer.periodic(1s)` drives a state machine over `(_currentBlockIndex, _currentRepeatIndex, _currentStepIndex, _remainingTime)`. `_moveToNextStep` handles step → repeat → next-block → done transitions. Three things to be aware of:

- **Step duration is computed, not stored, for `'distance'` steps**: `_getStepDuration` divides target distance by target speed (converted from km/h to m/s). `WorkoutCalculator` uses the same formula — keep both implementations consistent.
- **Background handling**: uses `WidgetsBindingObserver` to detect `AppLifecycleState.paused/resumed`; on resume it computes the wall-clock delta and calls `_adjustTimerAfterPause`, which can cascade through multiple steps if the app was backgrounded for a long time. It also posts an ongoing `flutter_local_notifications` notification that re-shows itself every 5 seconds via `Future.delayed` — the loop self-terminates when `_isRunning && !_isPaused` becomes false.
- **TTS** (`flutter_tts`) is configured for background playback. On iOS, `_initAudio` sets the audio session category to `playback` with `mixWithOthers`; on Android it uses queue mode `1`. Voice announcements come from `_getStepAnnouncement`, which also branches on `stepType`.

### Playable abstraction (`playable.dart`)

`Playable` is a tiny lifecycle interface (`start/stop/pause/resume/isPaused/isStopped`) and `PlayableGroup` fans calls out to children. `SpeedWidget` and `StepWidget` both implement `Playable`. Note: `WorkoutExecutionScreen` does **not** currently use `PlayableGroup` to coordinate them — `SpeedWidget` auto-starts its own GPS stream in `initState`, and `StepWidget` is declared but not mounted from any screen. If you wire up pedometer/step display, plug both widgets into a `PlayableGroup` driven by the execution screen's play/pause/stop instead of relying on auto-start.

### Sensors and permissions

- **GPS**: `SpeedWidget` (`speed_widget.dart`) uses `geolocator` with `LocationAccuracy.bestForNavigation`. It keeps a rolling 10-second queue (`_speedReadings`) and displays the **average**, not the instantaneous speed, to smooth GPS jitter. The pace indicator is a `syncfusion_flutter_gauges` `SfRadialGauge` driven by `targetPace - currentPace` in seconds/km (clamped ±20). It also handles permission denial and re-acquisition retries with backoff.
- **Pedometer**: `StepWidget` requests `Permission.activityRecognition` and listens to `Pedometer.stepCountStream`.
- iOS plist entries and Android manifest permissions live under `ios/Runner/` and `android/app/src/main/` — if you add a new sensor, update both.

### Formatting conventions

`lib/utils/format_util.dart` is the single source of truth for user-facing strings (`formatSpeed` → `min:ss/km`, `formatDuration` → `HH:MM:SS`, `formatDistance` → `m`/`km`, plus `*ForSpeech` variants for TTS). `workout_detail.dart` has duplicate local `_formatSpeed`/`_formatDuration` helpers — prefer `FormatUtil` when editing.

Speed throughout the codebase is **km/h** as a `double`. Distance is **meters** as a `double` or `int`. Conversions to m/s use `speed / 3.6`.

## Conventions

- Dart 3 / Flutter with `flutter_lints` enabled. No custom lint overrides in `analysis_options.yaml`.
- State management: `provider` for the database singleton only; everything else is plain `StatefulWidget` + `setState`.
- After editing any drift table or DAO, regenerate code with `build_runner` before running.
- Don't hand-edit `*.g.dart` files.
