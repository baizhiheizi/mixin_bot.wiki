[MixinBot](https://github.com/baizhiheizi/mixin_bot) is a Ruby SDK (gem version 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) Go SDK and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) Node SDK.

## Project overview

MixinBot combines three surfaces in one gem:

- A **REST SDK** ([`MixinBot::API`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)) exposing every Mixin Network endpoint, from profile and asset reads to Safe UTXO transfers, multisig, Blaze messaging, inscriptions, invoices, and RPC.
- A **Thor-based CLI** (`mixinbot`) invoking any API method from the shell with JSON kwargs, listing callable methods, and emitting a machine-readable schema.
- An **optional MVM** suite (`lib/mvm/`) — Mixin Virtual Machine helpers for cross-chain bridges, NFTs (ERC-721/1155), contract registry, and chain scanning.

The gem parallels the official Go and Node SDKs; `rake mixin_bot:api_coverage` enforces no missing endpoints.

Requirements: **Ruby >= 3.2**, **Bundler 2.5+** recommended, and the optional `mixin` CLI when calling native transaction encoders.

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage.
- [[Getting Started|Getting-Started]] — install, configure, and run your first call.
- [[Configuration|Configuration]] — `MixinBot::Configuration`, key aliasing, keystores, multiple bots.
- [[Architecture|Architecture]] — module composition, HTTP client, request lifecycle.
- [[API Reference|API-Reference]] — every domain module in one place.
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select, build, verify, sign, submit.
- [[CLI|CLI]] — `mixinbot call`, `list`, `schema`, and output formats.
- [[Transactions|Transactions]] — transaction envelope and encoder/decoder.
- [[Utils & Crypto|Utils-Crypto]] — JWT signing, Ed25519/Curve25519 helpers, address utils.
- [[MVM|MVM]] — Bridge, NFT, Registry, Scan.
- [[Errors & Error Handling|Errors-Error-Handling]] — `APIError` hierarchy, retry/throttle semantics.
- [[Models|Models]] — `ApiEnvelope` and domain models.
- [[Development|Development]] — tests, RuboCop, coverage, OpenSpec workflow.
- [[For Agents|For-Agents]] — `AGENTS.md` and `llms.txt` indexes.

```mermaid
flowchart LR
  CLI[mixinbot CLI] --> API[MixinBot::API]
  Bot[Bot script] --> API
  Config[MixinBot::Configuration] --> API
  API --> Client[MixinBot::Client]
  Client --> Mixin[Mixin Network REST]
  API --> Utils[MixinBot::Utils]
  API --> MVM[MVM helpers]
```
