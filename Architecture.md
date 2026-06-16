## Module composition

`MixinBot::API` (`lib/mixin_bot/api.rb`) composes one module per domain area through Ruby `include`. The full module list (44 modules) covers profile/users, assets, transfers, transactions, multisig, messaging, snapshots, deposits, withdrawals, NFTs, inscriptions, auth, pin/tip, RPC, and an `External`/`ComputerApi` delegation layer.

```mermaid
flowchart LR
  CLI[CLI Thor] --> API[MixinBot::API]
  Config[MixinBot::Configuration] --> API
  API --> Client[MixinBot::Client Faraday]
  API --> Modules[Domain Modules]
  Modules --> Client
  Client --> Mixin[Mixin Network REST]
```

Top-level helpers on `MixinBot::API` itself: `access_token`, `client_id`, `utils`, `encode_raw_transaction`, `decode_raw_transaction`, plus `*_native` variants that shell out to the `mixin` CLI.

## HTTP client

`MixinBot::Client` (`lib/mixin_bot/client.rb`) wraps Faraday with:

- **Base URL** — `https://{config.api_host}` with `User-Agent: mixin_bot/<VERSION>`.
- **Auth** — every request signs a JWT via `MixinBot::Utils.access_token` (Ed25519 for 64-byte session keys, RS512 otherwise) and sends `Authorization: Bearer ...`.
- **Retries** — Faraday `:retry` middleware (max 2, exponential backoff with jitter) for `Faraday::ConnectionFailed` / `Faraday::TimeoutError`.
- **Logging** — `response :logger` when `config.debug` is true.

Entry points: `get`, `post`, plus the explicit `fetch_get`, `fetch_post`, `fetch_post_array` (the latter for JSON-array bodies such as `/users/fetch` and `/safe/keys`). Every response becomes a `MixinBot::Models::ApiEnvelope` (see [[Models]]), which delegates `[]` / `dig` / `key?` to both the envelope and the inner `data` hash.

## Request lifecycle

```mermaid
sequenceDiagram
  participant Caller
  participant Client
  participant Utils
  participant Mixin as Mixin API
  Caller->>Client: get/post with kwargs
  Client->>Utils: access_token(method,uri,body)
  Utils-->>Client: JWT
  Client->>Mixin: HTTP request with Bearer
  Mixin-->>Client: JSON envelope
  Client->>Client: parse_response! map errors
  Client-->>Caller: ApiEnvelope
```

`parse_response!` raises mapped errors via `Client::ErrorMapper` for status 401/403/429/≥500 and for any envelope whose `error` key is present. Successful bodies are wrapped in `ApiEnvelope` so callers can use either `res['data']['user_id']` or the flattened `res['user_id']`.
