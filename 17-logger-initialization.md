---
trigger: model_decision
description: "When setting up, initializing, or modifying application logging, AppInit, or logger DI"
---
> **Suggested Antigravity activation:** Model Decision — `when configuring, initializing, or modifying application logging, AppInit, or logger DI`. Set this in the Customizations panel for this rule file.

---

## 17. Logger Initialization & Architecture (`flutter_remote_logging`)

This guide covers the initialization pipeline, dependency injection wiring, and environment configuration for `flutter_remote_logging`.

### 1. Related Environment Variables (`AppEnv`)

Logging configuration is exposed through the abstract `AppEnv` interface in `lib/configuration/envied/app_env.dart` and implemented per environment (`dev_env.dart`, `prod_env.dart`) via `envied`:

| Environment Variable | Dart Getter | Type | Description |
| :--- | :--- | :--- | :--- |
| `LOGGER_SERVER_URL` | `appEnv.loggerServerUrl` | `String` | Base gateway URL for remote log ingestion (e.g. `https://logs.tenant.example.com`). |
| `LOGGER_CHANNEL` | `appEnv.loggerChannel` | `String` | Channel identifier for grouping logs by tenant or application stream. |

Remote forwarding is controlled by the persisted user setting `AppSettings.allowRemoteLogging` (defaults to `false`).

---

### 2. Network Invoker for Logging (`LoggerNetworkInvoker`)

Located in `lib/data/network/invoker/logger_network_invoker.dart`:
- Annotated with `@singleton`.
- Extends `DioNetworkInvoker with LoggerMixin<LoggerNetworkInvoker>`.
- Injects a dedicated `Dio` configured with `baseUrl: appEnv.loggerServerUrl` and app local logger (prevent log loop when a network error occurred).
- Operates independently from the primary business API client to prevent logging traffic from interfering with business requests.

---

### 3. Logging Repository & Injectable Registration (`LoggingRepositoryImpl`)

Located in `lib/domain/repositories/logging_repository.dart` and `lib/data/repositories/logging_repository_impl.dart`:

```dart
@Singleton(as: LoggingRepository)
class LoggingRepositoryImpl implements LoggingRepository {
  @preResolve
  @factoryMethod
  static Future<LoggingRepositoryImpl> create(
    LoggerNetworkInvoker invoker,
    AppEnv appEnv,
    SettingsRepository settingsRepository,
  ) async {
    final repository = LoggingRepositoryImpl(invoker: invoker, appEnv: appEnv);
    final settingsResult = await settingsRepository.getSettings();
    final allowRemoteLogging = settingsResult.fold(
      (_) => const AppSettings().allowRemoteLogging,
      (settings) => settings.allowRemoteLogging,
    );
    await repository.setRemoteLoggingEnabled(
      allowRemoteLogging: allowRemoteLogging,
    );
    return repository;
  }
}
```

- When `allowRemoteLogging` is `true`, initializes `FlutterRemoteLogging.initRemote(...)` and starts forwarding via `unawaited(logger.start(invoker))`.
- When `allowRemoteLogging` is `false`, initializes `FlutterRemoteLogging.initLocalOnly(...)` (console-only, no SQLite log DB, no network calls).
- Toggling the setting in `SettingsView` triggers `UpdateSettingsUseCase`, which calls `LoggingRepository.setRemoteLoggingEnabled(...)` to stop the previous pipeline (`stop(flush: false)` for remote) and switch immediately.

> **Critical DI Ordering (`@preResolve`):**
> Because `LoggingRepositoryImpl.create` is marked `@preResolve` + `@factoryMethod`, Injectable generates an asynchronous initialization step (`await gh.singletonAsync<LoggingRepository>(..., preResolve: true)`) that runs after `SharedPreferences`, `SettingsRepository`, `AppEnv`, and `LoggerNetworkInvoker` are ready, guaranteeing logging is active before any dependent services, cubits, or UI elements are constructed.

---

### 4. Strict Startup Initialization Order

The application startup sequence in `lib/main.dart` and `lib/configuration/app_init.dart` must strictly follow this order:

1. **`runZonedGuarded` boundary (`lib/main.dart`)**:
   Wrap the app execution in `runZonedGuarded`. Any uncaught error escaping the zone is logged:
   ```dart
   (e, s) {
     Logger('main').severe('Uncaught error in runZonedGuarded', e, s);
   }
   ```
2. **Flutter Bindings (`lib/main.dart`)**:
   `WidgetsFlutterBinding.ensureInitialized();` must be invoked before any plugins or asynchronous platform channels.
3. **Locale Setup (`lib/main.dart`)**:
   `await LocaleSettings.useDeviceLocale();` ensures translations are ready before UI build.
4. **App Initialization (`AppInit().init(environment)`)**:
   - **Step 4a — DI & Remote Logging (`configureDependencies`)**:
     `await configureDependencies(environment);`
     GetIt resolves dependencies in order:
     1. `AppEnv` (compile-time env values)
     2. `LoggerNetworkInvoker` (logger HTTP client)
     3. `initRemoteLogging` (waited via `@preResolve`, starts forwarding via `logger.start(invoker)`, registers `RemoteLogging`)
   - **Step 4b — Framework Error Hook (`lib/configuration/app_init.dart`)**:
     Redirect all Flutter framework errors to the logger:
     ```dart
     FlutterError.onError = (details) {
       log.severe('Uncaught error', details.exception, details.stack);
     };
     ```
   - **Step 4c — Startup Log Confirmation**:
     `log.config('App initialized');`
5. **Widget Tree Execution (`runApp`)**:
   `runApp(TranslationProvider(child: AppRoot(...)));`
   All subsequent Cubits, Repositories, and Widgets can safely log knowing `flutter_remote_logging` is fully active.

---

### 5. Local-Only Loggers (`lib/utils/loggers.dart`)

For internal components that must **never** forward logs to the remote server, the app provides detached local loggers configured in `lib/utils/loggers.dart`:

```dart
final Logger appLocalLogger = AppLocalLogger._new().log;

final class AppLocalLogger {
  AppLocalLogger._internal() {
    log = Logger.detached('AppLocal');
    log.onRecord.listen(_printRecord);
    log.level = Level.ALL;
  }

  factory AppLocalLogger._new() {
    return _instance ??= AppLocalLogger._internal();
  }

  static AppLocalLogger? _instance;

  late Logger log;
}
```

> Create a dedicated logger for LoggerNetworkInvoker that does not send logs to server in loop.

#### Why and When to Use Local-Only Loggers:
1. **Preventing Infinite Loops**: `loggerNetworkInvokerLogger` is detached so that the HTTP client transmitting remote log batches never sends its own internal network logs back into the remote logger pipeline.
2. **Local-Only Diagnostics**: Use `appLocalLogger` whenever output should strictly stay in the developer console (e.g. verbose transport diagnostics, local-only debugging) without being transmitted across the network or consuming remote log ingestion bandwidth.
3. **Detached Mechanics**: `Logger.detached(...)` disconnects the logger from the root hierarchy, meaning `RemoteLogging`'s listeners will not receive records emitted to it. Instead, `_printRecord` prints formatted timestamps, padded levels, errors, and stack traces directly to the console.

