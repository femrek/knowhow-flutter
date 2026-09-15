---
trigger: glob
globs: "lib/data/**, lib/domain/models/**, lib/core/error/**"
---
> **Suggested Antigravity activation:** Glob — `lib/data/**, lib/domain/models/**, lib/core/error/**`. Set this in the Customizations panel for this rule file.

---

## 5. Model Conversion (Mapping) Flow

To maintain strict layer separation, follow this model architecture:

```text
[ OpenAPI Schema DTO ] (modules/openapi, generated)
       │
       ▼ (Mapped inside data/mappers/, via NetworkResult<T> pattern match)
[ Local Entity ] (lib/data/models/ — ONLY if this feature needs offline persistence)
       │
       ▼ (Mapped inside Repository)
[ Domain Model ] (lib/domain/models/ — pure Dart, Freezed, used by BLoC & UI)
```

**Rule for Agents — Local Entity is conditional, not automatic:**
- If the feature has **no offline/DB caching requirement**, map the OpenAPI `Schema` DTO **directly to the Domain Model** inside the Repository implementation. Do not create a `*_entity.dart` file "just in case."
- Only create a Local Entity (`lib/data/models/<name>_entity.dart` + `json_annotation`/`freezed` serialization) when the feature explicitly requires local persistence (e.g. offline-first caching, a local DB table). In that case the flow is DTO → Entity (persisted) → Domain Model (read back out), as shown above.

**NEVER use an OpenAPI Schema DTO or a `NetworkResult<T>` directly inside a BLoC or UI Widget.** Always resolve to a Domain Model wrapped in `Right`, or a `Failure` wrapped in `Left`, inside the Repository implementation (`lib/data/repositories/`).

---

## 6. Error Handling Contract (`lib/core/error/failure.dart` & `fpdart`)

A single, pure-Dart sealed `Failure` hierarchy is used to represent errors crossing from Data → Domain → UI. However, instead of throwing these failures, this project uses **`fpdart`** to return an **`Either<Failure, T>`**. This enforces functional error handling and ensures all errors are explicitly handled at compile-time.

```dart
// lib/core/error/failure.dart — pure Dart, no imports from domain/data/ui
sealed class Failure {
  final String message;
  const Failure(this.message);
}

final class NetworkFailure extends Failure {
  const NetworkFailure(super.message);
}

final class ApiFailure extends Failure {
  final int statusCode;
  final Object? raw;
  const ApiFailure({required this.statusCode, this.raw})
      : super('Request failed with status $statusCode');
}

final class ValidationFailure extends Failure {
  const ValidationFailure(super.message);
}

final class UnknownFailure extends Failure {
  const UnknownFailure(super.message);
}
```

- **Data layer**: Repository implementations catch `NetworkResult<T>` variants (see Rule 5 in `08-networking-openapi-auth.md`) or generic exceptions and return them as `Left(Failure)`. Successes are returned as `Right(DomainModel)`.
- **Domain layer**: Repository interfaces and UseCases both return `Future<Either<Failure, T>>`. UseCases never import `dart_network_layer_core`.
- **UI layer**: BLoCs/Cubits await the UseCase and use `.fold(...)` to match the `Left` (error) or `Right` (success) side, emitting the corresponding state. No generic `try/catch` blocks should be used for business flow in BLoCs.
