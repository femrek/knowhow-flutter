---
trigger: model_decision
description: "When creating a new feature, file, or deciding where code should live"
---
> **Suggested Antigravity activation:** Model Decision — `when creating a new feature, file, or deciding where code should live`. Set this in the Customizations panel for this rule file.

---

## 3. Directory Layout & Package Structure (Feature-First)

```text
lib/
├── core/                            # Framework-free shared kernel (pure Dart, zero Flutter/Dio deps)
│   ├── error/
│   │   └── failure.dart             # Sealed Failure hierarchy (NetworkFailure, ValidationFailure, UnknownFailure, ...)
│   └── utils/                       # Cross-cutting pure-Dart helpers (formatters, validators, etc.)
│
├── config/                          # Environment & Global App Configurations
│   ├── env/                         # Envied configuration interfaces and implementations
│   │   ├── app_env.dart             # Abstract AppEnv interface
│   │   ├── dev_env.dart             # @Envied implementation for DEV
│   │   └── prod_env.dart            # @Envied implementation for PROD
│   └── constants/                   # Non-environment constants (dimensions, keys)
│
├── di/                              # Dependency Injection (GetIt + Injectable)
│   ├── injection.dart               # @InjectableInit initialization setup
│   └── modules/                     # External modules (Dio, AppAuth, Network Invoker, Env)
│       ├── network_module.dart      # Dio + Fresh interceptor + DioNetworkInvoker provider
│       └── auth_module.dart         # FlutterAppAuth + SecureStorage provider
│
├── domain/                          # Pure Business Logic (ZERO Flutter/Dio/dart_network_layer dependencies)
│   ├── models/                      # Immutable Domain Entities (Freezed)
│   │   └── user.dart
│   ├── repositories/                # Abstract Repository Interfaces (Contracts)
│   │   ├── user_repository.dart
│   │   └── auth_repository.dart     # Abstract interface for auth flows & session state
│   └── use_cases/                   # Interactors / Business Use Cases
│       ├── auth/                    # Dedicated auth use cases (check local/session status, login, logout)
│       └── get_user_profile_use_case.dart
│
├── data/                            # Data Layer (APIs, generated commands, mappers)
│   ├── models/                      # Local Database Entities / DTO Mappers — OPTIONAL, see §5
│   │   └── user_entity.dart
│   ├── mappers/                     # NetworkResult<T> / Schema DTO -> Domain Model or Failure
│   │   └── user_mapper.dart
│   └── repositories/                # Repository Implementations (SSOT & Caching)
│       ├── user_repository_impl.dart
│       ├── auth_repository_impl.dart # Implements domain/repositories/auth_repository.dart
│       ├── session_refresher.dart   # Dedicated Keycloak token refresh service
│       └── secure_token_storage.dart # Implements fresh_dio's TokenStorage via FlutterSecureStorage
│
├── routing/                         # Application Navigation
│   ├── app_router.dart              # @AutoRouterConfig() main router
│   ├── app_router.gr.dart           # AutoRoute generated code
│   └── guards/                      # Route guards (e.g., AuthGuard injecting CheckLocalAuthStatusUseCase)
│       └── auth_guard.dart
│
├── ui/                              # Presentation Layer
│   ├── core/                        # Shared UI components & Design System
│   │   ├── bloc/                    # Global BLoCs / Cubits (e.g. login/login_cubit.dart)
│   │   ├── widgets/                 # Reusable buttons, inputs, dialogs
│   │   └── theme/                   # Color schemes, typography, ThemeData, spacing tokens
│   └── features/                    # Feature-by-Folder Modular Structure
│       └── <feature_name>/
│           ├── viewmodel/           # Feature BLoC / Cubit and States
│           │   ├── feature_bloc.dart
│           │   ├── feature_event.dart
│           │   └── feature_state.dart
│           └── view/                # @RoutePage() screens, split Page/View (see §4 Rule 8.13)
│               ├── feature_page.dart   # DI-wiring wrapper ONLY — @RoutePage(), resolves BLoC via GetIt, no layout
│               ├── feature_view.dart   # The actual screen UI — never touches GetIt
│               └── widgets/         # Small, composable, presentation-only widgets local to this feature
│
├── modules/
│   └── openapi/                     # GENERATED — do not hand-edit. Regenerate via `make generate`.
│
└── main.dart                        # Production Entry Point
```

**Test mirror:** every layer above has a corresponding `test/` subtree mirroring its path (e.g. `test/domain/use_cases/get_user_profile_use_case_test.dart`). See §10.

**Feature-first is mandatory:** a new feature's BLoC, states, views, and feature-local widgets always live together under `ui/features/<feature_name>/`. Only promote a widget to `ui/core/widgets/` once a second feature genuinely needs it (DRY, not speculative reuse).
