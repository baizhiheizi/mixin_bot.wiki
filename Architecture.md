## Module composition

`MixinBot::API` ([lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)) composes ~30 domain modules through Ruby `include`. Each module owns one slice of the Mixin REST API.

Modules include: `Me`, `User`, `Session`, `Asset`, `NetworkAsset`, `Network`, `Fiat`, `Chain`, `Transfer`, `Transaction`, `Output`, `Snapshot`, `Payment`, `Multisig`, `Message`, `EncryptedMessage`, `Blaze`, `Attachment`, `Auth`, `Pin`, `Tip`, `App`, `Code`, `Rpc`, `ComputerApi`, `Inscription`, `Conversation`, `Deposit`, `Withdraw`, plus legacy counterparts (`LegacyUser`, `LegacyMultisig`, `LegacyOutput`, `LegacyTransfer`, `LegacyTransaction`, `LegacySnapshot`, `LegacyPayment`, `LegacyCollectible`).

```mermaid
flowchart LR
  CLI[CLI Thor] --> API[MixinBot::API]
  Config[MixinBot::Configuration] --> API
  API --> Client[MixinBot::Client Faraday]
  API --> Modules[Domain Modules]
  Modules --> Client
  Client --> Mixin[Mixin Network REST]
```

## HTTP client

`MixinBot::Client` ([lib/mixin_bot/client.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/client.rb)) is a Faraday-based wrapper with JSON request/response middleware and a retry middleware (max 2 retries on `Faraday::ConnectionFailed` / `TimeoutError`). When `config.debug` is `true`, it installs a logger.

Public methods:

- `get(uri, **kwargs)`
- `post(uri, body, **kwargs)`
- `fetch_get`, `fetch_post`, `fetch_post_array` — return nested `data` payloads

Each request is authenticated via `authorization_headers`, which calls `MixinBot::Utils.access_token` to sign a JWT. Responses are wrapped in `MixinBot::Models::ApiEnvelope`. Access nested data with `res['data']` or delegated lookup `res['key']` (delegates into `data` when present).

## Request lifecycle

```mermaid
sequenceDiagram
  participant Caller
  participant Client
  participant Utils
  participant Mixin as Mixin API
  Caller->>Client: get/post with kwargs
  Client->>Utils: sign_token(method,uri,body)
  Utils-->>Client: JWT
  Client->>Mixin: HTTP request with Bearer
  Mixin-->>Client: JSON envelope
  Client->>Client: parse_response! map errors
  Client-->>Caller: ApiEnvelope
```

Errors raised during `parse_response!` flow through `MixinBot::ErrorMapper` to typed `MixinBot::APIError` subclasses — see [[Errors & Error Handling]].

Source: [lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb), [lib/mixin_bot/client.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/client.rb), [lib/mixin_bot/models/api_envelope.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/models/api_envelope.rb)
