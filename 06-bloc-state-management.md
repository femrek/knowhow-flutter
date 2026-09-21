---
trigger: glob
globs: "lib/**/bloc/**, **/*_bloc.dart, **/*_cubit.dart, **/*_state.dart"
---
> **Suggested Antigravity activation:** Glob — `lib/**/bloc/**, **/*_bloc.dart, **/*_cubit.dart, **/*_state.dart`. Set this in the Customizations panel for this rule file.

---

### 🔄 Rule 3: BLoC / State Management Rules (`flutter_bloc`)

1. **One Cubit per Feature / Complex Screen**: Keep state management scoped to the feature folder (`lib/ui/features/<feature>/viewmodel/`). **Always use `Cubit` instead of `Bloc`** unless you have a strict requirement for event stream transformations (like `debounce` or `switchMap`), which is rare.
2. **Global Auth State**: Global authentication state must use a `Cubit` (`LoginCubit`) and be placed in `lib/ui/core/bloc/login/`. It should be provided at the app's global scope (`AppRoot`), injected via GetIt (`@lazySingleton`), and orchestrate domain use cases (`LoginUseCase`, `CheckAuthSessionStatusUseCase`, `LogoutUseCase`). See `18-auth-setup.md`.
3. **Immutable States**: States MUST be immutable (use `freezed`).
4. **Always use UseCases between Cubits and Repositories**: Cubits MUST NEVER inject or call Repositories directly. Always create and inject a `UseCase` to act as an intermediary (even if it just forwards the call to the repository).
    * **How to create a UseCase:** Define a class in `lib/domain/use_cases/`, inject the required repository interfaces via the constructor, and expose a single `call(...)` method that executes the logic. Annotate the class with `@injectable` for DI (see `05-dependency-injection.md` for an example).
5. **UI Rebuild Optimization**: Use `BlocBuilder` with `buildWhen` or `BlocSelector` to avoid unnecessary widget rebuilds.
6. **Error states carry a `Failure`, never a raw exception**: BLoC states that represent an error hold a `core/error/failure.dart` `Failure` instance (or a UI-friendly message derived from it), never a `DioException`, `NetworkErrorResult`, or other data-layer type.
7. **`StatefulWidget`'s local `setState` is only for transient, UI-only state** — animation controllers, `TextEditingController`/`ScrollController` position, a locally expanded/collapsed toggle with no business meaning. The moment state needs to be shared, persisted, or drives business logic, it belongs in a BLoC/Cubit, not `setState`.
