---
trigger: glob
globs: "lib/ui/**"
---
> **Suggested Antigravity activation:** Glob — `lib/ui/**`. Set this in the Customizations panel for this rule file.

---

### 🧩 Rule 8: Widget Composition Rules (Native Flutter Patterns)

This is what "Flutter-native" means in this project: idiomatic widget composition using Flutter's own toolkit (small widgets, `const` constructors, builder/slot parameters, `Key`s), not a substitute for the state/DI/routing stack above.

1. **No business logic in `build()`.** `build()` methods only read BLoC state and return widgets. Any computation, formatting, or branching that isn't purely visual belongs in the BLoC, a use case, or a pure helper function.
2. **Extract, don't nest.** If a `build()` method exceeds ~60–80 lines or nests more than ~4 levels deep, split it into private widget classes (not private `_buildX()` helper methods — those still rebuild as part of the parent and hide from the widget-inspector/const-optimizer). Prefer many small `StatelessWidget`s.
3. **Composition over configuration.** Don't add another boolean parameter to branch behavior inside a widget — split into two widgets, or expose a `builder`/`child` slot so callers compose the variation themselves (Open/Closed, §1). When a slot has an obvious default rendering, provide that default and let the builder only override it — the common case should need zero configuration, and callers reach for the builder to customize appearance, not to unlock a feature that could have just defaulted on.
4. **`const` constructors everywhere possible.** Every new widget should have a `const` constructor; flag any widget that could be `const` but isn't.
5. **`StatelessWidget` by default** (see Rule 3.6) — reserve `StatefulWidget` for transient, UI-only state.
6. **Use `BlocBuilder`/`BlocSelector`/`buildWhen`, never manual `setState`, to react to BLoC state** — this is the Flutter-native rebuild-optimization mechanism this stack relies on (ties to Rule 3.4).
7. **No direct network/database/DI-locator calls inside `View`s or feature widgets.** A `View` receives its BLoC via `context.read`/`BlocBuilder`, already provided above it in the tree — never `GetIt.I<T>()` inside a `View`'s `build()`. The only place `GetIt.I<T>()` is allowed is the thin `<Feature>Page` composition-root wrapper (Rule 8.13, Rule 2.3).
8. **No hardcoded strings/colors/sizes.** Colors/spacing/typography come from `ui/core/theme/`; all user-facing text comes from `slang` (Rule 7). No inline hex colors, no literal copy.
9. **Every custom widget takes a `Key? key`** and forwards it via `super.key`.
10. **One public widget per file**, file name matches widget name in `snake_case`, placed under the feature's `pages/widgets/` or promoted to `ui/core/widgets/` once reused (§3).
11. **No `BuildContext` used across async gaps** without a guard: `if (!context.mounted) return;` after every `await` before touching `context`.
12. **Accessibility is not optional:** semantic labels on icons/images, tap targets ≥48dp, respect `MediaQuery.textScaler`.
13. **Every screen is split into a `Page` and a `View` — this is the one sanctioned place `GetIt` may appear in `lib/ui`.**
    - **`<Feature>Page`** (`pages/<feature>_page.dart`): the class annotated `@RoutePage()`. Its *only* job is DI wiring — resolve the BLoC/Cubit via `GetIt.I<T>()` inside `BlocProvider(create: ...)`, fire any initial event (e.g. `..checkSession()`), and render the `<Feature>View` as `child`. A `Page` must contain **zero** layout, styling, or business logic. If it starts growing a `Scaffold`, `Column`, or conditional UI, that code has drifted out of scope and belongs in the `View`.
    - **`<Feature>View`** (`pages/<feature>_view.dart`): the real screen widget — all layout, all `BlocBuilder`/`BlocSelector` usage, all composed sub-widgets. It reads its BLoC from context (already provided by the `Page`) and **never** calls `GetIt.I<T>()` itself.
    - This split is what makes §4 Rule 2.3 / §11's "no `GetIt` in widgets" rule enforceable in practice: the rule applies in full to `View`s, feature widgets, use cases, and repositories — the `Page` wrapper is the single named exception, and it earns that exception precisely by doing nothing else.
    - A `View` should be directly testable/usable with a mocked BLoC without ever touching `GetIt` — if it can't be, the split wasn't done correctly.

    ```dart
    // pages/login_page.dart — composition root, nothing else
    @RoutePage()
    class LoginPage extends StatelessWidget {
      const LoginPage({super.key});

      @override
      Widget build(BuildContext context) {
        return BlocProvider(
          create: (_) => GetIt.I<LoginCubit>()..checkSession(),
          child: const LoginView(),
        );
      }
    }

    // pages/login_view.dart — the actual screen, GetIt-free
    class LoginView extends StatelessWidget {
      const LoginView({super.key});

      @override
      Widget build(BuildContext context) {
        return BlocBuilder<LoginCubit, LoginState>(
          builder: (context, state) {
            // ...actual UI...
          },
        );
      }
    }
    ```
