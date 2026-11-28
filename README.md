<div align="center">

# Flutter Feature-First Boilerplate

**A production-ready Flutter starter built around a Feature-First architecture, Riverpod 3 and a CLI that generates features for you.**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.11-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Riverpod](https://img.shields.io/badge/Riverpod-3.x-00B4AB)](https://riverpod.dev)
[![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-lightgrey)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE.md)

</div>

---

## 📖 About

Starting a new Flutter app usually means spending the first days on the same things: networking, token storage, routing, auth, logging, localization, themes and folder structure. This boilerplate gives you all of that out of the box, so you can clone it, rename it and start writing features right away.

It follows a **pragmatic Feature-First architecture**. Each feature keeps its own UI, state, data access and models in one place, without the extra layers of strict Clean Architecture (no UseCases, no abstract repositories you never swap out). The rules are described in [ARCHITECTURE.md](ARCHITECTURE.md).

### ✨ Features

- 🧱 **Feature-First structure**: each business domain lives in `lib/features/<name>/`
- ⚡ **CLI generator**: `dart run scripts/generate.dart feature <name>` creates a full feature module from stubs
- 🔄 **One-command rename**: change the app name and bundle ID on every platform with `rename.sh`
- 🔐 **Auth flow included**: Google Sign-In, Sign in with Apple, secure token storage, route guards, and a dev token shortcut for local testing
- 💳 **In-app purchases**: a payment feature with product loading and server-side validation models
- 🌐 **Networking**: preconfigured Dio client with an auth interceptor and Talker logging
- 💾 **Caching**: SharedPreferences, Secure Storage and JSON-file cache behind one interface
- 🌍 **Type-safe i18n** with slang (English and Ukrainian included), plus a script to add languages
- 🎨 **Light and dark themes** that follow the system setting
- 🪵 **In-app logs** via Talker: HTTP requests, errors and app events
- 🧪 **Tests with coverage**: example tests for the API client, cache, auth and payment, plus an HTML coverage report script

---

## 🎬 Feature Generator in Action

One command creates a complete feature module, then `build_runner` generates the Freezed and Riverpod code:

```bash
dart run scripts/generate.dart feature goal
dart run build_runner build -d
```

<p align="center">
  <img src="docs/generator.gif" width="800" alt="Generating the goal feature: running the generator, build_runner output and the resulting folder structure in the IDE"/>
</p>

The result is a ready-to-use `lib/features/goal/` folder with a Freezed model, a Riverpod provider, a repository wired to `ApiClient`, `Talker` and `AppCache`, a `widgets/` folder and a screen.

---

## 🛠 Tech Stack

| Area | Packages |
|---|---|
| **State management & DI** | [flutter_riverpod](https://pub.dev/packages/flutter_riverpod), [riverpod_annotation](https://pub.dev/packages/riverpod_annotation), [riverpod_generator](https://pub.dev/packages/riverpod_generator) |
| **Routing** | [go_router](https://pub.dev/packages/go_router) with auth redirects |
| **Networking** | [dio](https://pub.dev/packages/dio), [talker_dio_logger](https://pub.dev/packages/talker_dio_logger) |
| **Models & JSON** | [freezed](https://pub.dev/packages/freezed), [json_serializable](https://pub.dev/packages/json_serializable) |
| **Storage & cache** | [shared_preferences](https://pub.dev/packages/shared_preferences), [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage), [path_provider](https://pub.dev/packages/path_provider) |
| **Authentication** | [google_sign_in](https://pub.dev/packages/google_sign_in), [sign_in_with_apple](https://pub.dev/packages/sign_in_with_apple) |
| **Payments** | [in_app_purchase](https://pub.dev/packages/in_app_purchase) |
| **Analytics** | [firebase_core](https://pub.dev/packages/firebase_core), [firebase_analytics](https://pub.dev/packages/firebase_analytics) (optional) |
| **Localization** | [slang](https://pub.dev/packages/slang), [slang_flutter](https://pub.dev/packages/slang_flutter), `flutter_localizations` |
| **Logging** | [talker_flutter](https://pub.dev/packages/talker_flutter) |
| **UI & notifications** | [toastification](https://pub.dev/packages/toastification), Material 3 |
| **Testing** | `flutter_test`, [http_mock_adapter](https://pub.dev/packages/http_mock_adapter), lcov |

---

## 📂 Project Structure

```text
lib/
├── core/                  # Global infrastructure, no UI
│   ├── api/               # Dio factory, API client, exceptions
│   ├── cache/             # Prefs / Secure / File cache, token store
│   ├── config/            # API config (--dart-define values)
│   ├── providers/         # Bootstrap providers (overridden in main.dart)
│   ├── router/            # GoRouter with auth redirects
│   ├── services/          # Analytics, notifications, generated services
│   └── utils/             # Talker logger
├── features/              # Isolated business features
│   ├── auth/              # Login, session, user, subscription
│   └── payment/           # In-app purchases and validation
├── shared/                # Reusable UI without business logic
│   └── themes/            # Light / dark themes
├── i18n/                  # slang translations
└── main.dart              # Entry point, ProviderScope, Talker
scripts/                   # Setup, rename, generators, tests, icons
test/                      # Unit and widget tests
```

Read [ARCHITECTURE.md](ARCHITECTURE.md) for the dependency rules and how features talk to each other.

---

## 🚀 Getting Started

### Prerequisites

- **Flutter SDK** 3.x (Dart 3.11+)
- **LCOV** (optional, for HTML coverage reports)
  - macOS: `brew install lcov`
  - Linux: `sudo apt-get install lcov`

### 1. Clone and set up

```bash
git clone https://github.com/kruger1984/flutter_feature_first_boilerplate.git my_new_app
cd my_new_app
chmod +x scripts/setup.sh
./scripts/setup.sh
```

`setup.sh` runs `flutter clean`, `flutter pub get`, slang generation, `build_runner`, and launcher icon generation if it is configured.

### 2. Rename the project

Change the app name and package ID (bundle identifier) on Android, iOS, Web and Desktop:

```bash
# Usage: ./scripts/rename.sh "Display Name" com.company.app
chmod +x scripts/rename.sh
./scripts/rename.sh "My Amazing App" com.mycompany.amazingapp
```

What it does:
- Updates the name and description in `pubspec.yaml`.
- Changes the Android `applicationId`, `namespace` and package folder structure.
- Updates iOS/macOS bundle IDs and app names in `Info.plist`.
- Rewrites all Dart imports to the new package name.
- Removes the old directories safely.

### 3. Run the app

```bash
flutter run --dart-define=API_BASE_URL=https://api.yourdomain.com/
```

---

## 🧰 CLI Tools

### Generate a feature

```bash
# Usage: dart run scripts/generate.dart feature <name> [--plain]
dart run scripts/generate.dart feature profile
```

Creates:

```text
lib/features/profile/
├── profile_screen.dart              # UI
├── providers/profile_pod.dart       # State & logic (Riverpod)
├── repository/profile_repository.dart  # Data access
├── models/profile.dart              # Freezed model (plain class with --plain)
└── widgets/                         # Feature-local widgets
```

Templates live in `scripts/stubs/`, so you can change them to match your own conventions.

### Generate a core service

```bash
# Usage: dart run scripts/generate.dart service <name>
dart run scripts/generate.dart service storage
```

Creates `lib/core/services/storage_service.dart` (Riverpod + Talker boilerplate).

### Code generation

`freezed` and `riverpod_generator` need `build_runner` to create the `.g.dart` and `.freezed.dart` files:

```bash
dart run build_runner build -d   # once
dart run build_runner watch -d   # on every change
```

### App icons

Put a source icon (1024×1024 recommended) at the path set in `flutter_launcher_icons.yaml`, then run:

```bash
chmod +x scripts/generate_icons.sh
./scripts/generate_icons.sh
```

---

## 🌐 Environment Configuration

Environment values are passed with `--dart-define`, so you can switch between Dev and Prod without changing code.

| Variable | Purpose | Default |
|---|---|---|
| `API_BASE_URL` | Base URL for the Dio client | `https://api.example.com/` |
| `DEV_AUTH_TOKEN` | Pre-issued backend token that skips the login flow (local development only) | empty |

```bash
flutter run \
  --dart-define=API_BASE_URL=https://api.yourdomain.com/ \
  --dart-define=DEV_AUTH_TOKEN=your_token
```

**Android Studio / IntelliJ:** open **Run → Edit Configurations…** and paste the flags into **Additional run args**.

---

## 🌍 Localization (i18n)

The project uses [slang](https://pub.dev/packages/slang) for type-safe translations and `flutter_localizations` for system widgets.

### Add a language

```bash
dart run scripts/add_language.dart
```

- **First run:** asks for the base language code (for example `en` or `uk`) and creates the initial config and base translation file.
- **Later runs:** asks for a new language code, creates its translation file and regenerates the classes.

### Edit translations manually

1. Open the JSON files in `lib/i18n/`.
2. Edit keys in the base file (`strings.i18n.json`) and the locale files (for example `strings_en.i18n.json`). The base locale is set in `slang.yaml`.
3. Regenerate the Dart classes:

```bash
dart run slang watch
```

### Use in code

```dart
// In widgets (rebuilds when the locale changes)
@override
Widget build(BuildContext context) {
  final t = Translations.of(context);
  return Text(t.home.title);
}

// In providers and business logic (no BuildContext needed)
final errorMessage = t.errors.network;
```

---

## 🧪 Testing and Coverage

```bash
chmod +x scripts/test_generator.sh

# All tests with an HTML coverage report
./scripts/test_generator.sh

# Tests for one feature, without coverage
./scripts/test_generator.sh --target test/features/auth/ --no-coverage
```

The report is written to `coverage/html/index.html`.

---

## ✅ Troubleshooting

If something does not build after renaming or pulling changes:

```bash
flutter clean
flutter pub get
dart run build_runner build -d
flutter run
```

---

## 📄 License

Released under the [MIT License](LICENSE.md).
