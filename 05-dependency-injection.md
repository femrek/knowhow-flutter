---
trigger: glob
globs: "lib/di/**"
---
> **Suggested Antigravity activation:** Glob — `lib/di/**`. Set this in the Customizations panel for this rule file.

---

### ⚙️ Rule 2: Dependency Injection Rules (`injectable` + `get_it`)

1. **Use Annotations**: Mark repositories with `@LazySingleton(as: AbstractRepository)`, use cases with `@injectable`, and BLoCs with `@injectable`.
2. **Third-Party & Async Registration via `@module`**: Register `Dio`, `DioNetworkInvoker`, `FlutterAppAuth`, `FlutterSecureStorage`, and `AppEnv` inside module classes. Register `RemoteLogging` with `@preResolve` and `@singleton` so remote logging is fully initialized before any service or UI runs.
3. **Constructor Injection Only**: Never call `GetIt.I<T>()` inside a `View`, feature widget, ViewModel, UseCase, or Repository. Inject all dependencies via class constructors — this is what makes Dependency Inversion (§1) real rather than aspirational. The **only** sanctioned exception is a screen's `<Feature>Page` composition-root wrapper, whose sole job is resolving the BLoC via GetIt and handing off to the `<Feature>View` — see §4 Rule 8.13.

```dart
// GOOD: Constructor injection with Injectable
@injectable
class GetUserProfileUseCase {
  final UserRepository _repository;

  GetUserProfileUseCase(this._repository);

  // Returns the Domain Model on success, or throws a Failure (see §6) on error.
  Future<User> call(int id) => _repository.getUser(id);
}
```

---

## 7. Dependency Injection Rules — Recap of Registration Targets

| What | Where | Annotation |
| :--- | :--- | :--- |
| `Dio` | `configuration/di/injectable_modules.dart` | `@module` + `@lazySingleton` |
| `DioNetworkInvoker` | `configuration/di/injectable_modules.dart` | `@module` + `@lazySingleton` |
| `FlutterAppAuth`, `FlutterSecureStorage` | `configuration/di/injectable_modules.dart` | `@module` + `@lazySingleton` |
| `AppEnv` | `configuration/envied/*_env.dart` | `@Singleton(as: AppEnv)` |
| `LoggerNetworkInvoker` | `data/network/invoker/logger_network_invoker.dart` | `@singleton` |
| `RemoteLogging` (`initRemoteLogging`) | `configuration/di/injectable_modules.dart` | `@module` + `@preResolve` + `@singleton` |
| Repositories | `data/repositories/*_impl.dart` | `@LazySingleton(as: AbstractRepository)` |
| Use Cases | `domain/use_cases/*.dart` | `@injectable` |
| BLoCs/Cubits | `ui/features/<feature>/bloc/*.dart` | `@injectable` |
| Route Guards | `routing/guards/*.dart` | `@singleton` |

