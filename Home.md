Welcome to the [MixinBot](https://github.com/baizhiheizi/mixin_bot) wiki — a Ruby SDK (gem 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official Go and Node SDKs and exposes authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM helpers.

## Project overview

MixinBot bundles three concerns into a single gem:

- **REST SDK** — `MixinBot::API` composes ~30 domain modules (Me, User, Asset, Transfer, Transaction, Blaze, Multisig, Inscription, Pin, etc.) over a Faraday-based HTTP client.
- **CLI** — a Thor-based `mixinbot` executable for exploring and calling every API method (`mixinbot call`, `list`, `schema`, `utils call/list`).
- **MVM helpers** — optional `MVM::Bridge`, `MVM::Nft`, `MVM::Scan`, `MVM::Registry` for the Mixin Virtual Machine (Ethereum-compatible smart contracts and NFTs).

It parallels the upstream SDKs [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client). The gem requires **Ruby >= 3.2** with **Bundler 2.5+** recommended. The optional `mixin` CLI is only required for the experimental `mixinbot node` subcommand.

Source: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [VERSION](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/version.rb).

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage.
- [[Getting Started|Getting-Started]] — install, configure, and make your first call.
- [[Configuration|Configuration]] — credentials, key aliases, and keystores.
- [[Architecture|Architecture]] — how modules compose over the HTTP client.
- [[API Reference|API-Reference]] — public methods grouped by domain.
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → verify → sign → submit.
- [[CLI|CLI]] — `mixinbot call`/`list`/`schema` and output formats.
- [[Transactions|Transactions]] — transaction envelope and encoder/decoder.
- [[Utils & Crypto|Utils-Crypto]] — address, crypto, encoder, decoder helpers.
- [[MVM|MVM]] — Bridge, Nft, Scan, Registry.
- [[Errors & Error Handling|Errors-Error-Handling]] — `APIError` hierarchy and retry semantics.
- [[Models|Models]] — `ApiEnvelope` and domain models.
- [[Development|Development]] — tests, RuboCop, coverage, OpenSpec workflow.
