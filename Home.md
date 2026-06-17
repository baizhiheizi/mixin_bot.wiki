Welcome to the MixinBot wiki — documentation for the Ruby SDK and CLI for [Mixin Network]((developers.mixin.one/redacted) The gem mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs.

## Project overview

MixinBot (gem version 2.3.0) bundles three layers behind a single `require 'mixin_bot'`:

- `MixinBot::API` — REST SDK covering assets, transfers, messages, multisig, NFTs, inscriptions, withdrawals, and the Safe UTXO pipeline.
- `mixinbot` CLI — Thor-based command surface for calling any API method from a shell.
- `MVM` — optional Mixin Virtual Machine helpers (Bridge, Nft, Scan, Registry) for cross-chain and NFT work.

Runtime requirements: Ruby ≥ 3.2, Bundler 2.5+ recommended, optional `mixin` binary for native encoder fallbacks. WebMock-powered offline test suite is the default; live mode requires `LIVE=1` plus `test/config.yml`.

## Quick links

- [Getting Started](Getting-Started) — install, configure, first call.
- [Configuration](Configuration) — credentials, keystores, multiple bots.
- [Architecture](Architecture) — module composition and HTTP lifecycle.
- [API Reference](API-Reference) — every domain method.
- [Safe Pipeline](Safe-Pipeline) — UTXO select → build → sign → submit.
- [CLI](CLI) — `mixinbot` command reference.
- [Errors & Error Handling](Errors-Error-Handling) — exception hierarchy and retry semantics.

## Repository map

```mermaid
flowchart LR
  Gem[gem mixin_bot] --> Core[MixinBot::API]
  Gem --> CLI[CLI mixinbot]
  Gem --> MVM[MVM helpers]
  Core --> Utils[MixinBot::Utils]
  Core --> Config[MixinBot::Configuration]
  Core --> Client[MixinBot::Client]
  Utils --> Crypto[Utils::Crypto]
  Utils --> Encoder[Utils::Encoder]
  MVM --> Bridge[MVM::Bridge]
  MVM --> Nft[MVM::Nft]
```

See [the project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) for installation and basic usage examples.
