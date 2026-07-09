## Module composition

[`MixinBot::API`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb) is the main REST facade. It composes ~40 domain modules through Ruby `include`:

- Core: `Me`, `User`, `Session`, `Asset`, `NetworkAsset`, `Network`, `Transfer`, `Transaction`, `Output`, `Snapshot`, `Payment`, `Multisig`, `Message`, `Blaze`, `Pin`, `Auth`, `App`, `Code`, `Rpc`, `ComputerApi`, `Tip`.
- Conversation: `Conversation`, `EncryptedMessage`.
- Cross-chain / NFT: `Inscription`, `Chain`, `Circle`, `External`, `Fiat`.
- Wallet ops: `Address`, `Attachment`, `Deposit`, `PinPayload`, `Turn`, `Withdraw`.
- Legacy (deprecated): `LegacyCollectible`, `LegacyUser`, `LegacyMultisig`, `LegacyOutput`, `LegacyPayment`, `LegacySnapshot`, `LegacyTransaction`, `LegacyTransfer`.

Each domain module exposes methods that delegate to the shared `client` (Faraday). Methods prefixed `safe_*` use the Safe UTXO pipeline; `legacy_*` variants emit a one-shot `ActiveSupport::Deprecation` warning via `MixinBot.deprecator`.

```mermaid
flowchart LR
  CLI["CLI Thor"] --> API["MixinBot::API"]
  Config["MixinBot::Configuration"] --> API
  API --> Client["MixinBot::Client Faraday"]
  API --> Modules["Domain Modules"]
  Modules --> Client
  Client --> Mixin["Mixin Network REST"]
```

## HTTP client

[`MixinBot::Client`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/client.rb) is a Faraday-based wrapper. It:

- Initializes a `Faraday.new` connection targeting `https://#{api_host}` with `json` request/response middleware and a `:retry` middleware (`max: 2`, exponential backoff on `Faraday::ConnectionFailed`/`TimeoutError`).
- Optionally attaches a `Faraday::Logger` when `config.debug` is true.
- Signs every request with a Bearer JWT produced by `MixinBot.utils.access_token(method, uri, body, ...)`.
- Returns a [`MixinBot::Models::ApiEnvelope`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/models/api_envelope.rb) parsed from `response.body`, raising typed errors via `ErrorMapper.raise_for!` when the envelope contains `error`.

Five public request methods: `get`, `post`, `fetch_get`, `fetch_post`, `fetch_post_array`. The returned `ApiEnvelope` exposes `res['data']` (payload) and `res['key']`-style delegated lookup (`method_missing` to the underlying Hash).

## Request lifecycle

```mermaid
sequenceDiagram
  participant Caller
  participant Client
  participant Utils
  participant Mixin as Mixin API
  Caller->>Client: get/post with kwargs
  Client->>Utils: sign_token(method, uri, body)
  Utils-->>Client: JWT
  Client->>Mixin: HTTP request with Bearer
  Mixin-->>Client: JSON envelope
  Client->>Client: parse_response! map errors
  Client-->>Caller: ApiEnvelope
```
