> **Suggested Antigravity activation:** Glob — `lib/data/**, modules/openapi/**`. Set this in the Customizations panel for this rule file.

---

### 🌐 Rule 5: Networking, OpenAPI & Authentication

This project uses [`dart_network_layer`](https://github.com/femrek/dart_network_layer) (`dart_network_layer_core` + `dart_network_layer_dio`) together with the [`dart-network-openapi-codegen`](https://github.com/femrek/dart-network-openapi-codegen) generator. There is **no** `dartz`/`Either`-style functional package in this stack — error handling is done entirely through `NetworkResult<T>`.

1. **`modules/openapi` is 100% generated — never hand-edit it.**
   Regenerate with `make generate` (defined in the project's root `makefile`, driven by `dart-network-openapi-codegen`). It reads the OpenAPI spec (`./openapi-spec.json`, fetched from the configured `SPEC_FILE_URL`) and outputs, into `modules/openapi`:
   - `RequestCommand<T extends Schema>` subclasses (one per endpoint, e.g. `GetUserCommand`)
   - `Schema` DTO classes
   - a shared base request class (`OpenapiDefinitionBaseRequest<T>`) as the one customization point for cross-cutting request behavior (e.g. default headers)

   **The only thing agents write by hand is the invoker** — everything else (commands, DTOs) comes from codegen. If an endpoint is missing or wrong, regenerate from an updated spec rather than hand-editing generated files.

2. **Create the invoker in `di/modules/network_module.dart`:**

```dart
// lib/di/modules/network_module.dart
@module
abstract class NetworkModule {
  @lazySingleton
  Dio dio(AppEnv env, Fresh<OAuth2Token> fresh) => Dio(
        BaseOptions(baseUrl: env.apiBaseUrl),
      )..interceptors.add(fresh); // fresh_dio handles token refresh

  @lazySingleton
  DioNetworkInvoker invoker(Dio dio) => DioNetworkInvoker(dio: dio);
}
```

3. **Send generated commands and pattern-match `NetworkResult<T>` — this is the ONLY error-handling contract in the app.** Never leak `DioException` past the Data layer, and never introduce `dartz`/`Either`/`fpdart` — `NetworkResult<T>`'s sealed hierarchy already gives exhaustive, type-safe handling natively via Dart 3 pattern matching:

```dart
// lib/data/repositories/user_repository_impl.dart
@LazySingleton(as: UserRepository)
class UserRepositoryImpl implements UserRepository {
  final DioNetworkInvoker _invoker;
  UserRepositoryImpl(this._invoker);

  @override
  Future<User> getUser(int id) async {
    final result = await _invoker.send(GetUserCommand(id: id));

    return switch (result) {
      SuccessResponseResult<UserDTO>(:final data) => data.toDomain(),
      SpecifiedResponseResult(:final statusCode, :final data) =>
        throw ApiFailure(statusCode: statusCode, raw: data),
      NetworkErrorResult(:final error) => throw NetworkFailure(error.message),
    };
  }
}
```

4. **Repositories translate `NetworkResult<T>` into either a Domain Model or a thrown `Failure`** (from `lib/core/error/failure.dart`), never the raw `NetworkResult`, `DioException`, or `NetworkErrorResult` itself. This is what keeps the Domain layer's `UserRepository` interface (`Future<User> getUser(int id)`) free of any `dart_network_layer` import while still getting exhaustive, type-safe error propagation. UseCases/BLoCs catch typed `Failure`s via `try/catch` and map them to BLoC error states.

5. **Token Refresh**: Configure `Fresh.oAuth2` on the `Dio` instance passed into `DioNetworkInvoker`, in `lib/di/modules/network_module.dart`. Use `flutter_appauth` for the OAuth2 PKCE login flow, and persist tokens via `flutter_secure_storage` (never `shared_preferences` for tokens).
