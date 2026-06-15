## Project overview

[MixinBot](https://github.com/baizhiheizi/mixin_bot) is a Ruby gem (v2.3.0) that provides both a REST SDK and a Thor-based CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs.

The gem composes three surfaces:

- **MixinBot::API** — authenticated REST SDK covering profile, assets, transfers, messaging, multisig, snapshots, NFTs, pins, and withdrawals
- **mixinbot CLI** — Thor-based command-line tool for ad-hoc API exploration and scripting
- **MVM** — optional Mixin Virtual Machine helpers (bridge, NFT, registry, scan)

Requirements: Ruby >= 3.2, Bundler 2.5+ recommended. Dependencies include Faraday (HTTP), Thor (CLI), EventMachine/Faye::WebSocket (Blaze), and the `jose` / `rbnacl` crypto suites.

## Quick links

- [[Getting Started|Getting-Started]] — install, configure, first call
- [[Configuration|Configuration]] — credentials, keystores, multi-bot
- [[Architecture|Architecture]] — module composition, HTTP client, request lifecycle
- [[API Reference|API-Reference]] — every public domain method
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit
- [[CLI|CLI]] — `mixinbot` command reference
- [[Errors & Error Handling|Errors-Error-Handling]] — exception hierarchy and retry rules
- [[Development|Development]] — tests, RuboCop, OpenSpec workflow

```mermaid
flowchart LR
  Caller[Ruby code or CLI] --> API[MixinBot::API]
  Config[MixinBot::Configuration] --> API
  API --> Client[MixinBot::Client Faraday]
  Client --> Mixin[Mixin Network REST]
  MVM[MVM helpers] --> Mixin
```

Source: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb), [lib/mixin_bot/version.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/version.rb).
