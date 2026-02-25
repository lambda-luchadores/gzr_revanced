# CLAUDE.md — gzr_revanced

AI assistant guide for the **Gleitzeitrechner** (flextime calculator) Flutter app. Read this before making changes.

---

## Project Overview

A Flutter application implementing German labor-law–compliant flextime tracking for Bundesbank employees. The app calculates net work time, enforces break rules, tracks daily/cumulative balances, and enforces time-window restrictions defined in `RegelungenGleitzeit.md`.

**App title at runtime**: `Gleitzeitrechner`
**Target platforms**: Web (primary, deployed via GitHub Pages), Android, iOS, macOS, Windows, Linux

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Dart `>=3.3.0 <4.0.0` |
| Framework | Flutter + Material Design 3 |
| State management | `provider ^6.1.2` (ChangeNotifier) |
| Persistence | `shared_preferences ^2.2.2` |
| i18n | `intl ^0.19.0` |
| Linting | `flutter_lints ^5.0.0` |
| Dev environment | Nix + devenv + direnv |
| CI/CD | GitHub Actions → GitHub Pages |

---

## Repository Layout

```
gzr_revanced/
├── lib/                        # All Dart source code
│   ├── main.dart               # App entry point, Provider setup
│   ├── models/
│   │   ├── work_day.dart       # Core data model + business logic
│   │   └── gleitzeit_settings.dart  # User settings + constants
│   ├── providers/
│   │   └── time_tracking_provider.dart  # ChangeNotifier, timers, state
│   ├── services/
│   │   └── storage_service.dart  # SharedPreferences abstraction
│   ├── screens/
│   │   ├── main_screen.dart    # Home page layout
│   │   └── settings_screen.dart  # Settings page
│   ├── widgets/
│   │   ├── time_display_card.dart       # Gross/net time display
│   │   ├── progress_indicator_card.dart # Daily progress bar
│   │   └── break_status_card.dart       # Break rules/status
│   └── theme/
│       └── bundesbank_theme.dart  # Colors, ThemeData
├── test/
│   └── widget_test.dart        # Smoke tests (template, not production-ready)
├── .github/workflows/
│   └── deploy.yml              # GitHub Pages deployment
├── devenv.nix                  # Nix environment (Flutter + Android SDK)
├── devenv.yaml                 # devenv config
├── .envrc                      # direnv hook
├── pubspec.yaml                # Package manifest
├── analysis_options.yaml       # Lint config (flutter_lints defaults)
├── RegelungenGleitzeit.md      # Business rules reference (German)
└── README.md                   # Minimal Flutter template readme
```

---

## Architecture

The app follows a **Provider + MVVM** pattern with strict layer separation:

```
Models (pure data)
  ↕ serialization
Services (I/O boundary)
  ↕ async read/write
Providers (business logic + state)
  ↕ ChangeNotifier
Screens / Widgets (UI, read via Consumer/context.watch)
```

### Layer responsibilities

**Models** (`lib/models/`) — Pure Dart classes. Contain computed properties and serialization but no I/O. Should remain immutable where possible; use `copyWith` patterns.

**Services** (`lib/services/`) — Abstracts external dependencies. `StorageService` is the only service; it wraps `SharedPreferences` and owns all storage keys as private constants.

**Providers** (`lib/providers/`) — Own mutable state, business logic, and timer lifecycles. `TimeTrackingProvider` is the single source of truth. It initializes on app start (`..initialize()`), runs a 1-second UI timer, and auto-saves every 60 seconds.

**Screens** (`lib/screens/`) — Stateless (or minimal StatefulWidget) page layouts. Read from Provider via `Consumer<TimeTrackingProvider>`.

**Widgets** (`lib/widgets/`) — Reusable, high-cohesion cards that receive data as constructor parameters (avoid direct Provider access inside widgets unless necessary).

**Theme** (`lib/theme/`) — Single source for colors and `ThemeData`. Never hard-code colors in widgets.

---

## Business Rules

All rules originate from `RegelungenGleitzeit.md`. Key constants live in `GleitzeitSettings` and `WorkDay`:

| Rule | Value |
|---|---|
| Flextime window | 06:00–20:00 |
| Core hours (Funktionszeit) | 09:00–15:00 |
| Break window (Pausenrahmen) | 11:15–14:30 |
| Mandatory break ≥6 h gross | 30 minutes |
| Mandatory break ≥9 h gross | 45 minutes |
| Daily work maximum | 10 hours net |
| Year-end balance cap | ±40 hours |
| Mobile work maximum | 60% of working days |

**Derived calculations** (all in `WorkDay`):
- `automaticBreakDuration` — computed from gross work time using the thresholds above
- `netWorkDuration` = gross − `totalBreakDuration` (automatic + manual)
- `overtime` = net − (weekly hours / 5)
- Balance stored cumulatively in `StorageService`

**Validation rules**:
- Start time must be ≥06:00 and ≤20:00
- Start time cannot be in the future
- Weekly hours setting: 1–60 h
- Mobile work percentage: 0–60%
- Balance warnings at ±10 h; errors at ±20 h

---

## Key Commands

```bash
# Install dependencies
flutter pub get

# Run on web (primary platform)
flutter run -d chrome

# Run on connected device
flutter run

# Analyze (lint + type check)
flutter analyze

# Run tests
flutter test

# Build web release
flutter build web --base-href /gzr_revanced/

# Format code
dart format lib/ test/
```

> The dev environment is managed by Nix + devenv. If `flutter` is not on PATH, run `direnv allow` in the repo root or `devenv shell`.

---

## Development Environment

The repo uses **Nix + devenv** for reproducible tooling:

- **`devenv.nix`** — declares Flutter SDK and Android tools
- **`devenv.yaml`** — devenv version pin
- **`.envrc`** — auto-activates the devenv shell via direnv

To enter the environment:
```bash
direnv allow          # once, then automatic on cd
# or
devenv shell
```

The `local.properties` file is auto-generated by Nix pointing to Nix-store Android SDK paths. Do not commit local changes to it.

---

## CI/CD

**File**: `.github/workflows/deploy.yml`

- Triggers on push to `main`
- Uses `subosito/flutter-action@v2` to install Flutter
- Uses `bluefireteam/flutter-gh-pages@v9` to build and deploy
- Deployed at `https://<org>.github.io/gzr_revanced/` with `baseHref: /gzr_revanced/`
- Requires `contents: write` and `pages: write` permissions

> The workflow targets the `main` branch, not `master`. Verify the default branch name when setting up a new fork.

---

## Coding Conventions

### Naming
- **Classes / enums**: `PascalCase`
- **Methods, variables, parameters**: `camelCase`
- **Private members**: prefix with `_` (e.g., `_storageService`, `_timer`)
- **Constants**: `camelCase` with `const` keyword (no ALL_CAPS)
- **Files**: `snake_case.dart`

### Dart / Flutter specifics
- Always use `const` constructors where possible
- Prefer `final` fields; avoid `var` unless mutation is required
- Use `context.mounted` checks before using `BuildContext` after any `await`
- Clean up timers in `dispose()` — never leave dangling `Timer` instances
- Use `try-catch` at async boundaries (storage reads/writes); propagate errors to the UI via SnackBar
- Do not use `print()` in production code; use `debugPrint()` or structured logging

### State management
- All state mutations go through `TimeTrackingProvider` — never mutate models directly from UI
- Call `notifyListeners()` only after state has been fully updated
- Keep `Consumer` scopes as narrow as possible to minimize rebuilds

### Theme
- Use only colors defined in `BundesbankColors` — never hard-code hex values in widgets
- Status colors: `successGreen` → on track, `warningOrange` → approaching limit, `errorRed` → over limit
- Respect Material 3 token hierarchy from `BundesbankTheme.lightTheme`

### Storage keys
All SharedPreferences keys are private constants inside `StorageService`:
- `_currentWorkDayKey` — active day
- `_settingsKey` — user settings
- `_workHistoryKey` — up to 365 days of history

Never reference storage keys outside `StorageService`.

---

## Data Flow

```
App start
  └─ TimeTrackingProvider.initialize()
       ├─ StorageService.init()
       ├─ _loadSettings()           → GleitzeitSettings
       └─ _loadOrCreateWorkDay()    → WorkDay (today)

Runtime (1-second tick)
  └─ _timer fires → notifyListeners() → UI rebuilds

Runtime (60-second tick)
  └─ _autoSaveTimer fires → StorageService.saveCurrentWorkDay()

User stops tracking
  └─ TimeTrackingProvider.stopTracking()
       ├─ WorkDay.endTime = now
       ├─ StorageService.saveToHistory(workDay)
       └─ StorageService.saveCurrentWorkDay(null)
```

---

## Testing

Tests live in `test/`. The only existing file (`widget_test.dart`) is a Flutter template smoke test — it does **not** cover actual business logic.

When writing new tests:
- Unit-test model logic (`WorkDay`, `GleitzeitSettings`) without Flutter dependencies
- Unit-test `StorageService` with a mocked `SharedPreferences` using `SharedPreferences.setMockInitialValues({})`
- Widget-test screens with a `ChangeNotifierProvider` wrapping a fake or real provider
- Run `flutter test` to execute all tests; run `flutter test --coverage` for coverage

---

## Common Pitfalls

1. **Timer leaks** — always cancel `_timer` and `_autoSaveTimer` in `dispose()`.
2. **Stale context after await** — check `context.mounted` before showing SnackBars or navigating.
3. **SharedPreferences not initialized** — `StorageService.init()` must be awaited before any read/write; it is called inside `TimeTrackingProvider.initialize()`.
4. **Web base-href** — the web build requires `--base-href /gzr_revanced/`; omitting it breaks routing on GitHub Pages.
5. **Break logic off-by-one** — break thresholds use `>=` (inclusive): ≥6 h → 30 min, ≥9 h → 45 min. Match this exactly in tests.
6. **CI branch mismatch** — the deploy workflow targets `main`, but the repo default may be `master`; check before merging.
