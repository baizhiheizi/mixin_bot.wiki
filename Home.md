[MixinBot](https://github.com/baizhiheizi/mixin_bot) is a Ruby SDK (gem version 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official Go and Node SDKs and exposes authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM helpers.

## Project overview

MixinBot delivers a complete Ruby interface to the Mixin Network bot API. Its three surfaces:

- **`MixinBot::API`** — REST SDK with ~30 domain modules composed via `include`.
- **`mixinbot` CLI** — Thor-based wrapper for exploring and invoking the API.
- **`MVM`** — optional helpers for the Mixin Virtual Machine (EVM-compatible).

The gem targets parity with [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client). Run `rake mixin_bot:api_coverage` to confirm no missing endpoints.

Requirements: Ruby >= 3.2, Bundler 2.5+. The optional `mixin` CLI in `PATH` enables native encoding helpers.

## Quick links

[Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) covers installation and basic usage. [[Getting Started|Getting-Started]] walks through configuration and your first call. [[Architecture|Architecture]] explains how the modules compose. [[API Reference|API-Reference]] documents each domain. [[Safe Pipeline|Safe-Pipeline]] is the recommended UTXO transfer path.

```mermaid
flowchart LR
  User[Developer] --> CLI[mixinbot]
  User --> Ruby[MixinBot::API]
  CLI --> Ruby
  Ruby --> Client[MixinBot::Client]
  Client --> Network[Mixin Network REST]
  Ruby -.-> MVM[MVM Helpers]
  MVM -.-> Network
```
