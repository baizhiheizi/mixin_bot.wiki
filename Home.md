## Project overview

MixinBot is a Ruby SDK (gem 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) Go SDK and the [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) Node SDK, exposing authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM helpers.

The gem ships in three layers:

- `MixinBot::API` - a REST SDK that composes ~40 domain modules through Ruby `include`
- `mixinbot` CLI - a Thor-based command surface for ad-hoc API exploration
- `MVM` - optional Mixin Virtual Machine helpers (`lib/mvm/`) for cross-chain and NFT flows

Runtime requirements: Ruby >= 3.2, Bundler 2.5+ recommended, and an optional `mixin` CLI binary for the native encoder helpers.

## Quick links

[Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) covers installation and basic usage. [[Getting Started|Getting-Started]] walks through configuration and your first call. [[Architecture|Architecture]] explains how the modules compose. [[API Reference|API-Reference]] documents each domain.

Source: [`lib/mixin_bot.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [`lib/mixin_bot/api.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb), [`lib/mixin_bot/version.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/version.rb).
