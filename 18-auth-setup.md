---
trigger: model_decision
description: "When working with authentication, Keycloak OIDC, token refresh, route guards, or login state"
---
> **Suggested Antigravity activation:** Model Decision — `when working with authentication, Keycloak OIDC, token refresh, route guards, or login state`. Set this in the Customizations panel for this rule file.

---

## 18. Authentication & Keycloak OIDC Setup

This project uses **Keycloak OpenID Connect (PKCE)** for authentication. The architecture is fully decoupled following clean architecture: Domain Use Cases orchestrate authentication, Repositories handle persistence and Keycloak tokens via `flutter_appauth`, and `fresh_dio` automatically handles network token injection and background refresh.

---

### 1. Architectural Overview & Component Responsibilities

```text
┌──────────────────────────────────────────────────────────┐
│ UI Layer                                                 │
│  - LoginPage / LoginView (lib/ui/features/login/)        │
│  - LoginCubit (lib/ui/core/bloc/login/)                  │
│  - AppRoot (lib/ui/app_root.dart)                        │
└───────────────▲──────────────────────────────────────────┘
                │ uses
┌───────────────┴──────────────────────────────────────────┐
│ Domain Layer                                             │
│  - AuthRepository (lib/domain/repositories/)             │
│  - Use Cases (lib/domain/use_cases/auth/):               │
│      • CheckLocalAuthStatusUseCase                       │
│      • CheckAuthSessionStatusUseCase                     │
│      • LoginUseCase                                      │
│      • LogoutUseCase                                     │
└───────────────▲──────────────────────────────────────────┘
                │ implemented by / used by
┌───────────────┴──────────────────────────────────────────┐
│ Data & Networking Layer                                  │
│  - AuthRepositoryImpl (lib/data/repositories/)           │
│  - SessionRefresher (lib/data/repositories/)             │
│  - SecureTokenStorage (lib/data/repositories/)           │
│  - NetworkModule (Fresh<OAuth2Token> interceptor)        │
│  - AuthModule (FlutterAppAuth, FlutterSecureStorage)     │
└──────────────────────────────────────────────────────────┘
```

---

### 2. Environment Configuration (`AppEnv`)

Authentication parameters are defined in `lib/config/env/app_env.dart` and populated via `envied`:

| Environment Property | Type | Description |
| :--- | :--- | :--- |
| `keycloakDiscoveryUrl` | `String` | OpenID Connect discovery endpoint (e.g. `https://<host>/realms/<realm>/.well-known/openid-configuration`). |
| `keycloakClientId` | `String` | Client ID registered in Keycloak (e.g. `agenda-analyzer-client`). |
| `keycloakRedirectUrl` | `String` | Custom scheme redirect URI for PKCE callback (e.g. `com.agenda.analyzer://login-callback`). |

---

### 3. Domain Contracts & Use Cases

#### 3.1 Repository Contract (`lib/domain/repositories/auth_repository.dart`)

```dart
abstract class AuthRepository {
  Future<void> login();
  Future<void> logout();
  Future<bool> get isLocallyAuthenticated;
  Future<bool> get isSessionAuthenticated;
  Future<void> refreshSession();
  Stream<bool> get authStateChanges;
}
```

#### 3.2 Dual-Tier Authentication Strategy

1. **Local Authentication (`isLocallyAuthenticated`)**:
   - Quick check: verifies if an access token exists in `FlutterSecureStorage`.
   - Non-blocking and offline-friendly.
   - **Used exclusively by `AuthGuard`** during routing to make instant navigation decisions without waiting on remote network calls.
2. **Session Authentication (`isSessionAuthenticated`)**:
   - Deep check: inspects token expiration timestamp (`exp`) via `JwtUtils.isExpired(token)`.
   - If expired, proactively triggers `refreshSession()` using the refresh token.
   - Returns `true` if valid or successfully refreshed; `false` otherwise.
   - **Used on application startup** by `LoginCubit.checkAuthStatus()` in `AppRoot`.

#### 3.3 Domain Use Cases (`lib/domain/use_cases/auth/`)

Every authentication interaction is mediated by a dedicated Use Case annotated with `@injectable`:
- `CheckLocalAuthStatusUseCase`: wraps `_authRepository.isLocallyAuthenticated`. Used by `AuthGuard`.
- `CheckAuthSessionStatusUseCase`: wraps `_authRepository.isSessionAuthenticated`. Used by `LoginCubit`.
- `LoginUseCase`: wraps `_authRepository.login()`. Used by `LoginCubit`.
- `LogoutUseCase`: wraps `_authRepository.logout()`. Used by `LoginCubit`.
- `WatchAuthStateUseCase`: wraps `_authRepository.authStateChanges`. Used by `LoginCubit` to reactively transition to unauthenticated state if the session is revoked.

---

### 4. Data Layer Architecture

#### 4.1 Token Storage (`lib/data/repositories/secure_token_storage.dart`)

Implements `fresh_dio`'s `TokenStorage<OAuth2Token>` and wraps `FlutterSecureStorage`:
- Persists keys `access_token` and `refresh_token`.
- Annotated with `@lazySingleton`.
- Provides `read()`, `write()`, and `delete()`.

#### 4.2 Session Refresher (`lib/data/repositories/session_refresher.dart`)

Dedicated service responsible for executing OAuth2 token refresh requests:
- Annotated with `@lazySingleton`.
- Injects `FlutterAppAuth`, `FlutterSecureStorage`, and `AppEnv`.
- Reads `refresh_token` from secure storage.
- Calls `_appAuth.token(TokenRequest(_env.keycloakClientId, _env.keycloakRedirectUrl, discoveryUrl: _env.keycloakDiscoveryUrl, refreshToken: refreshToken))`.
- Persists the newly obtained `access_token`, `refresh_token`, and `id_token`.
- Returns a fresh `OAuth2Token(accessToken: ..., refreshToken: ..., tokenType: 'Bearer')`.
- **Error Discrimination (Revocation vs. Transient)**:
  - If the refresh endpoint returns a permanent authentication rejection (such as HTTP 400 `invalid_grant`, or `PlatformException` indicating the refresh token has expired or been revoked), throw `AuthRevokedFailure` (or a dedicated permanent revocation exception).
  - For transient network connectivity drops or socket timeouts, throw a standard `AuthFailure` / `NetworkFailure`.

#### 4.3 Auth Repository Implementation (`lib/data/repositories/auth_repository_impl.dart`)

Coordinates authentication flows across Keycloak, secure storage, and `Fresh<OAuth2Token>`:
- Annotated with `@LazySingleton(as: AuthRepository)`.
- **Reactive Auth State (`authStateChanges`)**:
  - Exposes `Stream<bool>` by mapping `_fresh.authenticationStatus`:
    ```dart
    @override
    Stream<bool> get authStateChanges => _fresh.authenticationStatus.map(
      (status) => status == AuthenticationStatus.authenticated,
    );
    ```
- **Login Flow**:
  - Initiates PKCE login via `_appAuth.authorizeAndExchangeCode(AuthorizationTokenRequest(...))` with scopes `['openid', 'profile', 'email', 'offline_access']` and prompt `['login']`.
  - Persists `access_token`, `refresh_token`, and `id_token` in secure storage.
  - Updates `Fresh<OAuth2Token>` via `_fresh.setToken(...)`.
- **Logout Flow**:
  - Reads stored `id_token`.
  - Ends the remote Keycloak SSO session via `_appAuth.endSession(EndSessionRequest(idTokenHint: idToken, postLogoutRedirectUrl: _env.keycloakRedirectUrl, discoveryUrl: _env.keycloakDiscoveryUrl))`.
  - Clears `access_token`, `refresh_token`, and `id_token` from `FlutterSecureStorage`.
  - Clears `Fresh<OAuth2Token>` via `_fresh.clearToken()`.
- **Refresh Flow**:
  - Calls `_sessionRefresher.refresh()` and notifies `_fresh.setToken(newToken)`.

---

### 5. Network & Fresh Token Interceptor (`lib/di/modules/network_module.dart`)

Token injection and automatic HTTP 401 refresh are managed by `fresh_dio`:

```dart
@module
abstract class NetworkModule with LoggerMixin<NetworkModule> {
  @lazySingleton
  Fresh<OAuth2Token> fresh(
    SecureTokenStorage tokenStorage,
    SessionRefresher sessionRefresher,
  ) {
    return Fresh.oAuth2(
      tokenStorage: tokenStorage,
      refreshToken: (token, client) async {
        log.info('Network request returned 401. Attempting token refresh...');
        try {
          return await sessionRefresher.refresh();
        } on AuthRevokedFailure catch (e, s) {
          log.severe('Permanent auth rejection during refresh; revoking token', e, s);
          // Only throw RevokeTokenException when the token is permanently revoked/invalidated by the server.
          // This tells fresh_dio to clear tokens and emit AuthenticationStatus.unauthenticated.
          throw RevokeTokenException();
        } on Object catch (e, s) {
          log.warning('Transient error during token refresh (offline/network drop)', e, s);
          // Do NOT throw RevokeTokenException() for transient/network errors,
          // otherwise an offline glitch will prematurely wipe the user's session!
          rethrow;
        }
      },
    );
  }

  @lazySingleton
  Dio dio(AppEnv env, Fresh<OAuth2Token> fresh) =>
      Dio(BaseOptions(baseUrl: env.apiBaseUrl))
        ..interceptors.add(fresh)
        ..interceptors.add(ErrorLogPayloadInterceptor());
}
```

---

### 6. Navigation & Route Guarding (`lib/routing/guards/auth_guard.dart`)

Route guarding follows Golden Rule 1 and the UseCase encapsulation pattern:
- Annotated with `@singleton`.
- Injects `CheckLocalAuthStatusUseCase` (Domain Use Case, **never** a Repository or Data-layer service).
- Performs a fast, non-blocking check on navigation:

```dart
@singleton
class AuthGuard extends AutoRouteGuard with LoggerMixin<AuthGuard> {
  new(this._checkLocalAuthStatusUseCase);

  final CheckLocalAuthStatusUseCase _checkLocalAuthStatusUseCase;

  @override
  Future<void> onNavigation(
    NavigationResolver resolver,
    StackRouter router,
  ) async {
    log.fine(() => 'Evaluating navigation to ${resolver.route.name}');
    if (await _checkLocalAuthStatusUseCase()) {
      log.info('User locally authenticated, proceeding to ${resolver.route.name}');
      resolver.next();
    } else {
      log.info('User unauthenticated locally, redirecting to LoginRoute');
      await router.push(const LoginRoute());
      resolver.next(false);
    }
  }
}
```

Routes protected by the guard are registered in `lib/routing/app_router.dart`:
```dart
AutoRoute(page: HomeRoute.page, guards: [getIt<AuthGuard>()]),
```

---

### 7. Global State & UI Flow

#### 7.1 Global Auth State (`lib/ui/core/bloc/login/`)

Global auth state is managed by `LoginCubit` (annotated with `@lazySingleton`):
- States (`LoginState` via `@freezed`):
  - `initial()`
  - `loading()`
  - `loaded()`
  - `failure(Failure failure)`
- Methods & Subscriptions:
  - `checkAuthStatus()`: checks `CheckAuthSessionStatusUseCase`. Emits `loaded` if valid, `initial` if unauthenticated, or `failure` on error.
  - Subscribes to `WatchAuthStateUseCase` (wrapping `_authRepository.authStateChanges`): whenever `authStateChanges` emits `false` (e.g., token revoked on server), automatically cancels active session and emits `LoginState.initial()`.
  - `loginWithKeycloak()`: calls `LoginUseCase`. Emits `loaded` on success, `failure` on error.
  - `logout()`: calls `LogoutUseCase`. Emits `initial` on success.

#### 7.2 Application Startup Bootstrap (`lib/ui/app_root.dart`)

`LoginCubit` is provided at the root of the widget tree in `AppRoot`:
```dart
BlocProvider(
  create: (_) {
    final cubit = _loginCubit ?? getIt<LoginCubit>();
    unawaited(cubit.checkAuthStatus());
    return cubit;
  },
  child: MaterialApp.router(
    routerConfig: _appRouter.config(),
  ),
)
```

#### 7.3 Feature Login Screen (`lib/ui/features/login/`)

- `LoginPage`: Thin `@RoutePage()` wrapper resolving to `LoginView`.
- `LoginView`: Uses `BlocConsumer<LoginCubit, LoginState>`:
  - On `LoginLoaded`: `context.router.replace(const HomeRoute())`.
  - On `LoginFailure`: shows SnackBar with `failure.toUiMessage()`.
  - Renders `KeycloakLoginButton` that triggers `context.read<LoginCubit>().loginWithKeycloak()`.

---

### 8. Dependency Injection Recap for Auth

| Component | File Path | Annotation |
| :--- | :--- | :--- |
| `FlutterAppAuth`, `FlutterSecureStorage` | `lib/di/modules/auth_module.dart` | `@module` + `@lazySingleton` |
| `SecureTokenStorage` | `lib/data/repositories/secure_token_storage.dart` | `@lazySingleton` |
| `SessionRefresher` | `lib/data/repositories/session_refresher.dart` | `@lazySingleton` |
| `AuthRepositoryImpl` | `lib/data/repositories/auth_repository_impl.dart` | `@LazySingleton(as: AuthRepository)` |
| `Fresh<OAuth2Token>` | `lib/di/modules/network_module.dart` | `@module` + `@lazySingleton` |
| `CheckLocalAuthStatusUseCase` | `lib/domain/use_cases/auth/check_local_auth_status_use_case.dart` | `@injectable` |
| `CheckAuthSessionStatusUseCase` | `lib/domain/use_cases/auth/check_auth_session_status_use_case.dart` | `@injectable` |
| `LoginUseCase` | `lib/domain/use_cases/auth/login_use_case.dart` | `@injectable` |
| `LogoutUseCase` | `lib/domain/use_cases/auth/logout_use_case.dart` | `@injectable` |
| `WatchAuthStateUseCase` | `lib/domain/use_cases/auth/watch_auth_state_use_case.dart` | `@injectable` |
| `AuthGuard` | `lib/routing/guards/auth_guard.dart` | `@singleton` |
| `LoginCubit` | `lib/ui/core/bloc/login/login_cubit.dart` | `@lazySingleton` |
