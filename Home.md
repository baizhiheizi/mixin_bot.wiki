## Project overview

MixinBot is a Ruby SDK (gem [v2.3.0](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/version.rb)) plus Thor-based CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official Go ([bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client)) and Node ([bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client)) SDKs and exposes authenticated REST calls, [Safe UTXO transfers](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api/transfer.rb), [Blaze messaging](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api/blaze.rb), [network asset catalogs](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api/network_asset.rb), inscriptions, invoices, [transaction encoding](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/transaction.rb), and [optional MVM helpers](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mvm.rb).

## Scope

The gem has three layers:

- `MixinBot::API` ([`lib/mixin_bot/api.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb)) — high-level Ruby SDK composed of ~40 domain modules through `include`.
- `mixinbot` CLI ([`lib/mixin_bot/cli.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb)) — Thor-based entry point for ad-hoc API interaction.
- `MVM` ([`lib/mvm.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mvm.rb)) — optional Mixin Virtual Machine helpers (Ethereum-compatible smart contracts, NFT, Bridge).

## Requirements

- Ruby >= 3.2
- Bundler 2.5+ recommended
- Optional `mixin` CLI binary for native encoder helpers (`encode_raw_transaction_native`, `decode_raw_transaction_native`)

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation + basic usage.
- [[Getting Started|Getting-Started]] — install, configure, first call.
- [[Configuration|Configuration]] — credentials, keystores, multi-bot setups.
- [[Architecture|Architecture]] — module composition, HTTP client, request lifecycle.
- [[API Reference|API-Reference]] — domain-by-domain public surface.
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select > build > sign > submit.
- [[CLI|CLI]] — `mixinbot call/list/schema` usage.
- [[Transactions|Transactions]] — envelope, encoder/decoder.
- [[Utils & Crypto|Utils-Crypto]] — address/crypto helpers.
- [[MVM|MVM]] — Bridge, NFT, Registry, Scan.
- [[Errors & Error Handling|Errors-Error-Handling]] — `APIError` hierarchy.
- [[Models|Models]] — `ApiEnvelope` and domain models.
- [[Development|Development]] — tests, RuboCop, OpenSpec.
