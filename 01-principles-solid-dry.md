---
trigger: always_on
---
> **Suggested Antigravity activation:** Always On. Set this in the Customizations panel for this rule file.

---

## 1. Guiding Principles: SOLID & DRY

Every rule in this document exists to enforce these principles concretely, using this project's actual stack (BLoC, Injectable/GetIt, AutoRoute) rather than generic advice.

| Principle | How it's enforced here |
|---|---|
| **S — Single Responsibility** | Each layer has exactly one job (§3–4): widgets render, BLoCs orchestrate UI state, use cases hold business rules, repositories fetch/cache data. A widget's `build()` never contains business logic; a BLoC never talks to Dio directly. |
| **O — Open/Closed** | Extend via composition: new UI variants are built by wrapping/parameterizing existing widgets (builders, slots, callbacks) instead of editing them to add branches. New API behavior is added via new `RequestCommand`s from codegen, not by hacking existing ones. |
| **L — Liskov Substitution** | Any class implementing a domain interface (`UserRepository`, `AuthRepository`) must be fully substitutable — no partial implementations, no throwing "unsupported" for a method the interface promises. |
| **I — Interface Segregation** | Domain repository interfaces and use cases expose only what their consumers need (e.g. `AuthRepository` exposing discrete local vs session authentication, consumed by specific Use Cases like `CheckLocalAuthStatusUseCase` for `AuthGuard`) — see `07-navigation-routing.md` and `18-auth-setup.md`. |
| **D — Dependency Inversion** | UI and Domain depend on abstractions, never concrete implementations. This is what `injectable` + `get_it` exist to wire up (Rule 2): BLoCs depend on UseCase/Repository *interfaces*, never on `Dio`, `DioNetworkInvoker`, or `*_impl.dart` classes directly. |

**DRY, concretely:**
- No duplicated widget trees — extract to `ui/core/widgets/` (cross-feature) or `ui/features/<feature>/view/widgets/` (feature-local).
- No duplicated mapping/business logic across repositories or use cases — extract to a shared mapper/helper in `core/` or `data/mappers/`.
- No repeated magic numbers, colors, or durations — use design tokens/theme (`ui/core/theme/`).
- No repeated user-facing strings — always through `slang` (Rule 7). No file should hand-roll a `switch` over `Failure` types more than once — centralize in a single mapper (`Failure` → UI message).
- Only one error-handling contract exists in the app (`NetworkResult<T>` → `Either<Failure, T>`, §6) — do not introduce a second one (no `dartz`, no alternative `Result` packages, and no ad hoc `try/catch` patterns in the UI layer that bypass `fpdart`).
