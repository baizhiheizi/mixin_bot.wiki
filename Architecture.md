## Module composition

`MixinBot::API` ([lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)) composes ~30 domain modules through Ruby `include`. Each module owns one slice of the API surface.

Included modules:

`Address`, `App`, `Asset`, `Attachment`, `Auth`, `Blaze`, `Chain`, `Code`, `Circle`, `ComputerApi`, `Conversation`, `Deposit`, `EncryptedMessage`, `External`, `Fiat`, `Inscription`, `LegacyCollectible`, `LegacyUser`, `LegacyMultisig`, `LegacyOutput`, `LegacyPayment`, `LegacySnapshot`, `LegacyTransaction`, `LegacyTransfer`, `Me`, `Message`, `Multisig`, `Network`, `NetworkAsset`, `Output`, `Payment`, `Pin`, `PinPayload`, `Rpc`, `Session`, `Snapshot`, `Tip`, `Transaction`, `Transfer`, `Turn`, `User`, `Withdraw`.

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

`MixinBot::Client` ([lib/mixin_bot/client.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/client.rb)) is a Faraday connection with a JSON request/response middleware pair and a retry middleware that retries `Faraday::ConnectionFailed` and `Faraday::TimeoutError` up to two times with exponential backoff.

Public methods:

- `get(path, **kwargs)` — query-string kwargs become URL parameters.
- `post(path, *args, **kwargs)` — `*args` arrays send as JSON arrays; `**kwargs` send as a compact JSON object.
- `fetch_get(path, query:)` — explicit query hash.
- `fetch_post(path, body:)` — explicit JSON object body.
- `fetch_post_array(path, array_body)` — explicit JSON array body.

Every response is parsed into `MixinBot::Models::ApiEnvelope`. Both `res['data']['user_id']` (envelope) and `res['user_id']` (flattened, delegated) work. Errors flow through `MixinBot::Client::ErrorMapper` into `MixinBot::APIError` subclasses.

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
