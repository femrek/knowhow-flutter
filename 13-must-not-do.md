> **Suggested Antigravity activation:** Always On. Set this in the Customizations panel for this rule file.

---

## 11. What the Agent Must NOT Do

- ❌ Introduce a replacement or second package for anything already in the stack table (§2) — no alternative state manager, DI container, router, HTTP client, or `Either`/`Result` package — without asking first.
- ❌ Hand-edit `modules/openapi` — regenerate from the spec instead (§5.1).
- ❌ Call `GetIt.I<T>()` inside a `View`, feature widget, UseCase, or Repository — constructor-inject instead. The *only* sanctioned exception is a screen's dedicated `<Feature>Page` wrapper (§4 Rule 8.13), whose sole responsibility is resolving the BLoC/Cubit via GetIt inside `BlocProvider(create: ...)` and handing off to the `<Feature>View`. A `Page` file must never contain layout, styling, or business logic — the moment it does, it's a `View` violating this rule (§4 Rule 2.3, §4 Rule 8.7).
- ❌ Put business logic, network calls, or DB access inside a widget's `build()` (§4 Rule 8.1, 8.7).
- ❌ Generate "god widgets" that mix layout, styling, networking, and validation in one file.
- ❌ Copy a widget with minor tweaks instead of parameterizing the original (composition over configuration, Rule 8.3).
- ❌ Put `Navigator`/`AutoRouter` calls, snackbars, or dialogs inside domain/data layers.
- ❌ Let a `DioException`, `NetworkErrorResult`, or `NetworkResult<T>` leak past the Data layer — always resolve to a Domain Model or `Failure` (§5.4, §6).
- ❌ Use `dynamic` typing to avoid modeling data properly — define explicit Freezed models/entities.
- ❌ Hardcode user-facing strings, colors, or spacing — use `slang` and theme tokens (Rule 7, Rule 8.8).
- ❌ Leave TODOs, `print()`/`debugPrint()` calls, or commented-out code in delivered output.
- ❌ Skip null-safety diligence (no unchecked `!` on values that can realistically be null).
- ❌ Create a Local Entity "just in case" when the feature has no offline requirement (§5).
