---
trigger: glob
globs: "lib/routing/**"
---
> **Suggested Antigravity activation:** Glob — `lib/routing/**`. Set this in the Customizations panel for this rule file.

---

### 🛣️ Rule 4: Navigation Rules (`auto_route`)

1. **Annotate Screens**: Annotate screen widgets with `@RoutePage()`.
2. **Type-Safe Routing**: Navigate using generated route objects (`context.router.push(FeatureRoute())`).
3. **Route Guards depend on Domain Use Cases, not Data**: Guards (e.g. `AuthGuard`) live in `lib/routing/guards/` and inject **domain use cases** (e.g. `CheckLocalAuthStatusUseCase`), never repositories or data layer services directly. This keeps routing consistent with Golden Rule 1 and UseCase encapsulation. See `18-auth-setup.md` for complete authentication architecture.

```dart
// lib/domain/use_cases/auth/check_local_auth_status_use_case.dart
@injectable
class CheckLocalAuthStatusUseCase with LoggerMixin<CheckLocalAuthStatusUseCase> {
  new(this._authRepository);
  final AuthRepository _authRepository;

  Future<bool> call() => _authRepository.isLocallyAuthenticated;
}

// lib/routing/guards/auth_guard.dart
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
