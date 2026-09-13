> **Suggested Antigravity activation:** Always On. This is the entry point — keep it short so it's cheap to load every session.

---

# Flutter Architecture & Coding Guidelines — Index

> **Notice for AI Coding Agents (Antigravity, Cursor, Windsurf, Claude Code, GitHub Copilot):**
> This project's architecture rules are split across the files in `.agents/rules/` listed below, instead of one large document. Each file covers one topic and is scoped so it only needs to load when it's actually relevant to the current task — check the table before assuming a rule doesn't exist.
>
> **If a requested change isn't clearly covered by a rule in any of these files, or seems to conflict with one, stop and ask the developer instead of guessing.** Do not silently pick a workaround, introduce a new package, or bend a layer boundary to make something "just work."

## How this is organized

Every file below was originally one section (or a small group of related sections) of a single guideline doc. Old `§N` cross-references you may see quoted elsewhere still map to these files via the table — e.g. "§4 Rule 8.13" lives in `10-widget-composition.md`.

Two of these (`01` and `13`) are marked **Always On** because they're short, foundational, and apply to every single change regardless of what file is being touched. Everything else is scoped by **Glob** (only loads when editing matching files) or **Model Decision** (the agent judges relevance from the description) — set these in Antigravity's Customizations panel per rule file so you're not paying the token cost of, say, the OpenAPI networking rules while editing a widget.

| File | Covers (old §) | Activation | One-line description |
|---|---|---|---|
| `01-principles-solid-dry.md` | §1 | Always On | SOLID principles and DRY rules mapped to this project's actual stack (BLoC/Injectable/AutoRoute) — the "why" behind every other file. |
| `02-tech-stack.md` | §2 | Model Decision | The full package table (flutter_bloc, auto_route, dio, openapi, envied, slang, etc.) and "don't introduce a competing package" rule. |
| `03-directory-layout.md` | §3 | Model Decision | The feature-first `lib/` folder structure, including the `pages/` Page+View split, and the rule for when a widget gets promoted to `ui/core/`. |
| `04-layer-boundaries.md` | §4 (Golden Rule 1) | Glob: `lib/**` | The one non-negotiable: strict UI → Domain ← Data dependency direction and what each layer may/may not import. |
| `05-dependency-injection.md` | §4 Rule 2, §7 | Glob: `lib/di/**` | `injectable`/`get_it` annotation rules, constructor-injection-only policy (with the Page-wrapper exception), and the DI registration recap table. |
| `06-bloc-state-management.md` | §4 Rule 3 | Glob: bloc/cubit files | One BLoC per feature, immutable Freezed states, UseCases over raw Repositories, `Failure`-typed error states, and when `setState` is actually OK. |
| `07-navigation-routing.md` | §4 Rule 4 | Glob: `lib/routing/**` | `auto_route` conventions: `@RoutePage()`, type-safe navigation, and route guards depending on Domain interfaces only. |
| `08-networking-openapi-auth.md` | §4 Rule 5 | Glob: `lib/data/**`, `modules/openapi/**` | `dart_network_layer` + OpenAPI codegen workflow, `NetworkResult<T>` handling, and OAuth2/token-refresh setup. Never hand-edit generated code. |
| `09-env-i18n-config.md` | §4 Rule 6–7 | Glob: config/i18n paths | `envied` environment config and `slang` i18n rules — no hardcoded strings, no hardcoded env values. |
| `10-widget-composition.md` | §4 Rule 8 | Glob: `lib/ui/**` | The actual "Flutter-native" widget rules: no logic in `build()`, `const` everywhere, composition over configuration, and the mandatory Page/View split (the one sanctioned place `GetIt` may appear). |
| `11-model-mapping-error-handling.md` | §5–6 | Glob: data/domain/error paths | DTO → (optional Local Entity) → Domain Model mapping flow, and the single `Failure` sealed-class error contract that crosses every layer. |
| `12-testing-naming-style-ci.md` | §8–9, §12 | Model Decision | CI layer-boundary enforcement, test-mirroring conventions, and lint/format rules. (Naming was split out — see `16` below.) |
| `13-must-not-do.md` | §11 | Always On | The consolidated "never do this" list — short, critical, and cheap enough to always keep loaded. |
| `14-agent-checklist.md` | §13 | Model Decision | The exact ordered steps to follow when adding a new feature or API endpoint end-to-end. |
| `15-analysis-options.md` | §14 | Model Decision | The canonical `analysis_options.yaml` contents — don't modify without reason. |
| `16-naming-conventions.md` | §10 | Always On | File/class/BLoC-event/state naming rules — applies to everything the agent creates, regardless of layer. |

## Why split like this

- **Antigravity loads `.agents/rules/*.md` per-file with its own activation mode** (Always On / Model Decision / Glob) — splitting by topic is what lets you actually get the token savings, not just organizational tidiness. A flat single file would load in full every session regardless of relevance.
- **Glob-scoped files only enter context when touching matching paths** — e.g. `08-networking-openapi-auth.md` won't load while you're editing a widget, and `10-widget-composition.md` won't load while you're touching the data layer.
- Three files stay **Always On** on purpose: `01` (principles), `13` (must-not-do), and `16` (naming) are short enough that keeping them always loaded is cheap, and they're exactly the kind of cross-cutting constraints you don't want the agent to miss just because it didn't judge them "relevant" to the current file or task.
