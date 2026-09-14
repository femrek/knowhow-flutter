---
trigger: glob
globs: "lib/routing/**"
---
> **Suggested Antigravity activation:** Glob — `lib/routing/**`. Set this in the Customizations panel for this rule file.

---

### 🛣️ Rule 4: Navigation Rules (`auto_route`)

1. **Annotate Screens**: Annotate screen widgets with `@RoutePage()`.
2. **Type-Safe Routing**: Navigate using generated route objects (`context.router.push(FeatureRoute())`).
3. **Route Guards depend on Domain, not Data**: Guards (e.g. `AuthGuard`) live in `lib/routing/guards/` and inject the **abstract domain interface** (`TokenStorage`), never the concrete `AuthService` implementation. This keeps routing consistent with Golden Rule 1 — it must not reach into the Data layer directly.

```dart
// lib/domain/repositories/token_storage.dart
abstract class TokenStorage {
  Future<bool> get isAuthenticated;
}

// lib/routing/guards/auth_guard.dart
@singleton
class AuthGuard extends AutoRouteGuard {
  final TokenStorage _tokenStorage;
  AuthGuard(this._tokenStorage);

  @override
  void onNavigation(NavigationResolver resolver, StackRouter router) async {
    if (await _tokenStorage.isAuthenticated) {
      resolver.next(true);
    } else {
      router.push(const LoginRoute());
    }
  }
}

// lib/data/services/auth_service.dart implements TokenStorage,
// wrapping FlutterAppAuth + secure token storage. Registered in DI as:
// @LazySingleton(as: TokenStorage)
```
