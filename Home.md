## Project overview

[MixinBot](https://github.com/baizhiheizi/mixin_bot) is the Ruby SDK (gem version **2.3.0**) and `mixinbot` CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) Go SDK and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) Node SDK, and exposes authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalog, inscriptions, invoices, mix addresses, transaction encoding, and optional **MVM** (Mixin Virtual Machine) helpers.

The gem is structured around a single facade class, `MixinBot::API`, that composes roughly 30 domain modules through Ruby `include`. A Faraday-based HTTP client (`MixinBot::Client`) signs every request with a JWT access token produced by `MixinBot::Utils.access_token` and returns responses wrapped in `MixinBot::Models::ApiEnvelope`. Errors are mapped to a structured `MixinBot::APIError` hierarchy that exposes `code`, `description`, `request_id`, `retryable?`, and `throttle?` predicates.

Ruby ≥ 3.2 is required (CI runs 3.2, 3.3, and 4.0); Bundler 2.5+ is recommended on Ruby 4. The optional `mixin` CLI is needed only for `encode_raw_transaction_native` / `decode_raw_transaction_native`.

## Library layout

| Area | Description |
|------|-------------|
| `MixinBot::API` | Facade composing ~30 domain modules (Me, User, Asset, Transfer, Transaction, Blaze, Multisig, Message, Inscription, etc.) |
| `MixinBot::Client` | Faraday HTTP client with built-in retries |
| `MixinBot::Configuration` | Credentials, hosts, key normalization |
| `MixinBot::Utils` | Address, Crypto, Decoder, Encoder |
| `MixinBot::Transaction` | Safe transaction envelope encoder/decoder |
| `MixinBot::Invoice`, `MixinBot::UrlScheme`, `MixinBot::MixAddress`, `MixinBot::Nfo`, `MixinBot::UUID` | Domain helpers |
| `MixinBot::Computer` | [Mixin Computer]((computer.mixin.one/redacted)) HTTP API |
| `MixinBot::BotAuth` | Bot-platform request signing |
| `MixinBot::Monitor` | YAML monitor messages and retry policy |
| `MVM` | Mixin Virtual Machine (Bridge, Nft, Scan, Registry) |

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage
- [[Getting Started|Getting-Started]] — configure credentials and run your first call
- [[Configuration]] — credentials, keystores, multiple bots
- [[Architecture]] — module composition and request lifecycle
- [[API Reference|API-Reference]] — every domain module
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit
- [[CLI]] — `mixinbot` command reference
- [[MVM]] — Mixin Virtual Machine helpers
- [[Development]] — tests, RuboCop, OpenSpec workflow

## Source files

- Top-level entry: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb)
- API facade: [lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)
- Client: [lib/mixin_bot/client.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/client.rb)
