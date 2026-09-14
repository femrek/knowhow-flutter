---
trigger: always_on
---
> **Suggested Antigravity activation:** Always On. Naming applies to every file/class the agent creates, regardless of layer or task — cheap enough to keep loaded every turn.

---

## Naming Conventions

- Files: `snake_case.dart`. Classes: `PascalCase`. Test files: `<subject>_test.dart`.
- BLoC events: `<Feature><Action>Requested` (e.g. `UserProfileFetchRequested`). States: `<Feature>Initial`, `<Feature>Loading`, `<Feature>Loaded`, `<Feature>Failure` (via `freezed` union).
- Repositories: interface `XRepository` in `domain/repositories/`, implementation `XRepositoryImpl` in `data/repositories/`.
- Widgets: file name matches the public class name in `snake_case` (`10-widget-composition.md` Rule 8.10); one public widget per file.
- Generated OpenAPI commands are named by the generator (do not rename generated files); wrap/alias in a mapper if a friendlier name is needed at the call site.
