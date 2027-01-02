# Android (Kotlin + Compose)

Architecture, build configuration, and security for native Android apps. Complements [ARCHITECTURE.md](../../architecture/ARCHITECTURE.md), [SECURITY.md](../../security/SECURITY.md), and [FIREBASE.md](../firebase/FIREBASE.md).

## Index

- [Architecture and Layers](#architecture-and-layers)
- [Package Structure](#package-structure)
- [Build Types and Release](#build-types-and-release)
- [Configuration and Secrets](#configuration-and-secrets)
- [Network and Authentication](#network-and-authentication)
- [Persistence and Backup](#persistence-and-backup)
- [Dependencies](#dependencies)
- [Tests](#tests)
- [Checklist](#checklist)

## Architecture and Layers

- **MVVM + Repository + DI (Hilt)**: `ViewModel` exposes state, `Repository` isolates data, `View` only renders.
- **Unidirectional flow**: events go up, state comes down. Use immutable `StateFlow`/`UiState`.
- **Independent domain**: `domain/` with no dependencies on Android, Retrofit, or Firebase.
- **Errors as data**: `Result<T>` or `UiState` with explicit loading/success/error.
- **DI by feature**: small, cohesive Hilt modules, not one giant module.

## Package Structure

```
app/src/main/java/com/example/app/
├── di/                 # Hilt modules
├── data/               # Data sources (api, local)
├── domain/             # Models and contracts
├── repository/         # Repository implementations
├── ui/
│   └── feature/        # View + ViewModel + components/
├── navigation/         # Routes and graph
└── utils/              # Constants and helpers
```

## Build Types and Release

| Configuration | Debug | Release |
|---------------|-------|---------|
| `applicationIdSuffix` | `.debug` | none |
| `isMinifyEnabled` | `false` | `true` |
| `isShrinkResources` | `false` | `true` |
| `buildConfigField("boolean", "DEBUG", ...)` | `true` | `false` |
| Network logging | `BODY` | `NONE` |
| Signing | debug keystore | release keystore (outside the repo) |

- Never pin `DEBUG = true` in `defaultConfig`.
- Enable `minify` + `shrinkResources` in release and keep `proguard-rules.pro` updated.
- Signing via environment variables/CI, never version `.jks`/`.keystore`.

## Configuration and Secrets

- Read URLs/keys from `local.properties` (ignored) or CI variables, not from code.
- Version a **filled** `local.properties.example` with the required keys and placeholders.
- Avoid two sources of truth for the same URL (e.g., a constant in code + `BuildConfig`).
- **Everything that goes into the APK is public**: client keys only identify the app, never authorize sensitive operations.
- Do not use a shared static bearer between app and backend; use short-lived user tokens.

## Network and Authentication

- Configure `networkSecurityConfig` and block cleartext in release.
- Do not leave `http://localhost` as the production default.
- Validate the token **on the server** (Firebase ID token, OAuth, or JWT with `exp`/signature).
- An OkHttp interceptor can inject the token, but never log it.
- Disable header/body logs in release; in debug, filter `Authorization` and personal data.
- Explicit timeouts (connect/read/write) and retry only on idempotent operations.

## Persistence and Backup

- `android:allowBackup="false"` or backup rules that exclude tokens, databases, and sensitive files.
- Prefer `EncryptedSharedPreferences`/Keystore for local secrets.
- Do not store tokens in plain `SharedPreferences` without encryption.
- Clear session and caches on logout.

## Dependencies

- Use a **version catalog** (`gradle/libs.versions.toml`) for all versions.
- Do not mix hardcoded versions with the catalog.
- Avoid duplicate dependencies or conflicting versions (e.g., two `okhttp-logging-interceptor`).
- Align `compileSdk`/`targetSdk` and keep BOMs (Compose, Firebase) updated.

## Tests

- Unit tests: JUnit + `kotlinx-coroutines-test` + Turbine for `Flow`.
- UI: Compose UI Test for critical screens.
- Instrumented: login flows and main navigation.
- CI running `assembleDebug`, `testDebugUnitTest`, and lint on every PR.

## Checklist

- [ ] Release without `DEBUG`, with minify/shrink and correct signing
- [ ] `allowBackup` disabled or with exclusions
- [ ] No hardcoded secrets or static bearer
- [ ] Network logs disabled in release
- [ ] `local.properties.example` documented
- [ ] Cleartext blocked and production URLs set
- [ ] Centralized versions and no duplicate dependencies
- [ ] Unit and UI tests running in CI
