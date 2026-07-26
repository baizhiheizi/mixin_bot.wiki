## Module composition

`MixinBot::API` includes domain modules for profiles, users, assets, transfers, transactions, outputs, snapshots, payments, multisig, messaging, Blaze, PIN, authentication, apps, RPC, and computer APIs. An API instance owns a `Configuration` and a Faraday-backed `Client`.

```mermaid
flowchart LR
  CLI[CLI] --> API[MixinBot API]
  Config[Configuration] --> API
  API --> Modules[Domain modules]
  API --> Client[Faraday client]
  Client --> Network[Mixin Network REST]
```

## HTTP client

`MixinBot::Client` signs requests with JWT access tokens, sends JSON through Faraday, retries connection and timeout failures, and maps responses to `MixinBot::Models::ApiEnvelope`. `get`, `post`, `fetch_get`, `fetch_post`, and `fetch_post_array` support common request shapes.

`res['data']` accesses the envelope payload; delegated lookup also permits `res['user_id']` when data is present.

## Request lifecycle

The client builds the request signature, obtains a bearer token, sends the HTTP request, parses the JSON envelope, maps API errors, and returns the envelope to the caller.
