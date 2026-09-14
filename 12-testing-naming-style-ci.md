---
trigger: model_decision
description: "When writing tests, naming files or classes, setting up CI, or checking style"
---
> **Suggested Antigravity activation:** Model Decision — `when writing tests, naming files/classes, setting up CI, or checking style`. Set this in the Customizations panel for this rule file.

---

## 8. Enforcing Layer Boundaries (CI, Not Just Prose)

Prose rules alone are not reliably followed by agents over time. Enforce Golden Rule 1 with an automated check that fails CI on violation, e.g.:

- A `custom_lint`/`import_lint` rule that forbids `lib/domain/**` from importing `package:dio/*`, `package:dart_network_layer_core/*`, `package:dart_network_layer_dio/*`, `package:openapi/*`, `package:flutter/*`, or `package:flutter_secure_storage/*`.
- Alternatively, a simple CI script:

```bash
# scripts/check_layer_boundaries.sh
if grep -rE "import 'package:(dio|dart_network_layer|openapi|flutter_secure_storage)" lib/domain; then
  echo "❌ Domain layer must not depend on Data/Flutter packages."
  exit 1
fi
if grep -rE "import 'package:(dio|dart_network_layer|openapi)" lib/ui; then
  echo "❌ UI layer must not import networking/data packages directly."
  exit 1
fi
```

Run this as a pre-commit hook or CI step. Agents should not treat this section as optional — it is what turns Golden Rule 1 from a suggestion into a build-breaking constraint.

---

## 9. Testing Conventions

1. **Mirror structure**: tests live under `test/` mirroring the `lib/` path (`lib/domain/use_cases/foo.dart` → `test/domain/use_cases/foo_test.dart`).
2. **Domain**: UseCases and pure logic get plain unit tests with mocked repository interfaces (`mocktail`). No Dio/network mocking belongs here.
3. **Data**: Repository implementations are tested against a mocked `INetworkInvoker`/`DioNetworkInvoker`, asserting correct `NetworkResult<T>` → `Failure`/Domain Model mapping.
4. **BLoC**: use `bloc_test` for event → state sequences; assert on emitted states, not on internal repository calls.
5. **Widgets**: give any non-trivial extracted widget (Rule 8.2) a `testWidgets` test using a fake/mock BLoC (`bloc_test`'s `MockBloc` or a `whenListen` stub) — assert on rendered output for each relevant state, not on BLoC internals.
6. **Every new Repository, UseCase, BLoC, and non-trivial widget added via the checklist in §11 requires a corresponding test file** — this is part of "done," not optional follow-up.

---

## 12. Style Conventions

- Format with `dart format lib/ test/`; lint with `very_good_analysis` via `analysis_options.yaml` (§2) — do not add a second lint package.
- Naming: see `16-naming-conventions.md` (Always On — always loaded, so not repeated here).
- Prefer expression bodies (`=>`) for short getters/functions.
- Document public widgets, use cases, and repository interfaces with `///` doc comments explaining intent, not implementation.
