MixinBot is a Ruby gem (v2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs and exposes the full REST surface plus Safe UTXO transfers, Blaze WebSocket messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM helpers.

## Project overview

The gem is composed of a REST SDK (`MixinBot::API`), a Faraday-based HTTP client (`MixinBot::Client`), a `MixinBot::Configuration` object that holds credentials and performs automatic Ed25519/Curve25519 key conversion, a transaction encoder/decoder (`MixinBot::Transaction` plus `MixinBot::Utils::Encoder`/`Decoder`), and a Thor-based `mixinbot` CLI.

The SDK is organized as a single `MixinBot::API` class that `include`s roughly forty domain modules under `lib/mixin_bot/api/`. Modules are grouped into Safe (`*::transfer`, `*::output`, `*::multisig`) and Legacy (`legacy_*`) variants. The optional `MVM` namespace under `lib/mvm/` provides Bridge, Nft, Registry, and Scan helpers for the Mixin Virtual Machine.

Runtime requirements: Ruby >= 3.2, Bundler 2.5+ recommended. The optional `mixin` CLI binary is detected at runtime and gates the experimental `mixinbot node` subcommands.

## Quick links

[Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) covers installation and basic usage. [[Getting Started|Getting-Started]] walks through configuration and your first call. [[Architecture|Architecture]] explains how the modules compose. [[API Reference|API-Reference]] documents each domain.

- **Source**: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)
- **Version**: `MixinBot::VERSION` in [lib/mixin_bot/version.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/version.rb)
