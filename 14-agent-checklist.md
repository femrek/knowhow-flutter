> **Suggested Antigravity activation:** Model Decision — `when adding a new feature or API endpoint end-to-end`. Set this in the Customizations panel for this rule file.

---

## 13. Agent Instructions Checklist (Before Generating Code)

When instructed to add a new feature or endpoint, follow these exact steps:

- [ ] **1. OpenAPI**: If the endpoint doesn't exist yet in `modules/openapi`, update the OpenAPI spec source and run `make generate`. Never hand-edit `modules/openapi`.
- [ ] **2. Domain**: Create abstract repository contract in `lib/domain/repositories/` and domain models in `lib/domain/models/` (Freezed, pure Dart).
- [ ] **3. Data**: Implement the repository in `lib/data/repositories/`, consuming the generated `RequestCommand` via `DioNetworkInvoker`. Pattern-match `NetworkResult<T>`, map success to the Domain Model, map failure to a `core/error/failure.dart` `Failure`. Add a Local Entity only if offline persistence is required (§5).
- [ ] **4. DI**: Add `@LazySingleton(as: Repository)` annotation so `injectable` registers it.
- [ ] **5. Domain (Use Case)**: Create UseCase class with `@injectable` if logic orchestration is required.
- [ ] **6. Presentation (BLoC)**: Create BLoC/Cubit in `lib/ui/features/<feature>/bloc/`, injecting the UseCase. Error states carry a `Failure`.
- [ ] **7. Presentation (UI)**: Split the screen into `<feature>_page.dart` (thin `@RoutePage()` DI wrapper, resolves the BLoC via `GetIt` in `BlocProvider(create: ...)`, no layout) and `<feature>_view.dart` (the actual UI, GetIt-free) per §4 Rule 8.13. All strings via `slang`. Follow widget-composition rules (§4 Rule 8): small `const` `StatelessWidget`s, `BlocBuilder`/`BlocSelector` for state, no hardcoded copy/colors.
- [ ] **8. Route**: Add the page to `lib/routing/app_router.dart` (guard with `AuthGuard` if needed) and run `build_runner`.
- [ ] **9. Tests**: Add unit tests for the UseCase and Repository, a `bloc_test` for the BLoC, and a `testWidgets` test for any non-trivial extracted widget (§9).
- [ ] **10. Run Code Gen**: Execute `flutter pub run build_runner build --delete-conflicting-outputs`.
- [ ] **11. Linting & Formatting**: Execute `dart format .` and `dart fix --apply` after EVERY file modification or feature completion to automatically resolve mechanical linter errors (like import ordering and styles). Ensure `dart analyze .` reports no issues.
- [ ] **12. Boundary check**: Run `scripts/check_layer_boundaries.sh` (or equivalent lint) before considering the feature done.
- [ ] **13. SOLID/DRY self-check**: Re-read §1 and §11 — does anything here duplicate existing logic, mix responsibilities, or depend on a concrete type instead of an interface?
