---
trigger: glob
globs: "lib/**/bloc/**, **/*_bloc.dart, **/*_cubit.dart, **/*_state.dart"
---
> **Suggested Antigravity activation:** Glob — `lib/**/bloc/**, **/*_bloc.dart, **/*_cubit.dart, **/*_state.dart`. Set this in the Customizations panel for this rule file.

---

### 🔄 Rule 3: BLoC / State Management Rules (`flutter_bloc`)

1. **One BLoC/Cubit per Feature / Complex Screen**: Keep state management scoped to the feature folder (`lib/ui/features/<feature>/bloc/`).
2. **Immutable States**: States MUST be immutable (use `freezed`).
3. **Use Cases over Repositories in BLoCs**: Inject `UseCases` into BLoCs rather than raw Repositories whenever business logic or orchestration is involved.
4. **UI Rebuild Optimization**: Use `BlocBuilder` with `buildWhen` or `BlocSelector` to avoid unnecessary widget rebuilds.
5. **Error states carry a `Failure`, never a raw exception**: BLoC states that represent an error hold a `core/error/failure.dart` `Failure` instance (or a UI-friendly message derived from it), never a `DioException`, `NetworkErrorResult`, or other data-layer type.
6. **`StatefulWidget`'s local `setState` is only for transient, UI-only state** — animation controllers, `TextEditingController`/`ScrollController` position, a locally expanded/collapsed toggle with no business meaning. The moment state needs to be shared, persisted, or drives business logic, it belongs in a BLoC/Cubit, not `setState`.
