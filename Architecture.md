## Module composition

`MixinBot::API` ([`lib/mixin_bot/api.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)) is a thin façade that `include`s ~40 domain modules. Each module is a Ruby `module API` mixin that contributes instance methods named after the corresponding Mixin REST endpoint.

Active modules include: `Address`, `App`, `Asset`, `Attachment`, `Auth`, `Blaze`, `Chain`, `Code`, `Circle`, `ComputerApi`, `Conversation`, `Deposit`, `EncryptedMessage`, `External`, `Fiat`, `Inscription`, `Me`, `Message`, `Multisig`, `Network`, `NetworkAsset`, `Output`, `Payment`, `Pin`, `PinPayload`, `Rpc`, `Session`, `Snapshot`, `Tip`, `Transaction`, `Transfer`, `Turn`, `User`, `Withdraw`, plus the `Legacy*` modules (`LegacyCollectible`, `LegacyMultisig`, `LegacyOutput`, `LegacyPayment`, `LegacySnapshot`, `LegacyTransaction`, `LegacyTransfer`, `LegacyUser`).

```mermaid
flowchart LR
  CLI[mixinbot CLI] --> API[MixinBot::API]
  Config[MixinBot::Configuration] --> API
  API --> Client[MixinBot::Client Faraday]
  API --> Modules[Domain Modules]
  Modules --> Client
  Client --> Mixin[Mixin Network REST]
```

## HTTP client

`MixinBot::Client` ([`lib/mixin_bot/client.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/client.rb)) wraps a `Faraday` connection against `https://#{config.api_host}` with `Content-Type: application/json` and a `User-Agent: mixin_bot/<version>` header.

- Retries on `Faraday::ConnectionFailed` and `Faraday::TimeoutError` (max 2, exponential backoff with jitter)
- Optional request logger when `config.debug`
- Five public verbs: `get(path, **query)`, `post(path, *args, **kwargs)`, `fetch_get(path, query:)`, `fetch_post(path, body:)`, `fetch_post_array(path, array_body)`
- All return a `MixinBot::Models::ApiEnvelope`

Authentication: every call signs a JWT via `MixinBot.utils.access_token(method, uri, body, exp_in:, scp:)` and sends it as `Authorization: Bearer <token>`. The access token uses `EdDSA` for 64-byte Ed25519 keys and `RS512` for PEM-encoded RSA keys.

## Request lifecycle

The HTTP layer delegates the JWT signing to `MixinBot::Utils` and the response parsing to `MixinBot::Client::ErrorMapper` (errors with a non-blank `error` block) or a status-based class picker for 401/403/429/5xx (no `error` block but bad status).

```mermaid
sequenceDiagram
  participant Caller
  participant API
  participant Client
  participant Utils
  participant Mixin as Mixin API
  Caller->>API: domain method call
  API->>Client: get/post with kwargs
  Client->>Utils: sign_token(method, uri, body)
  Utils-->>Client: JWT (EdDSA or RS512)
  Client->>Mixin: HTTP request with Bearer
  Mixin-->>Client: JSON envelope
  Client->>Client: parse_response! map errors
  Client-->>API: ApiEnvelope
  API-->>Caller: envelope (data + delegated lookup)
```

`ApiEnvelope#[]` first checks the top-level keys, then falls through to `data[k]`, mirroring the legacy `merge!` flatten behaviour. `res['data']` always returns the original envelope payload.
