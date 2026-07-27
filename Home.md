## Project overview

[MixinBot](https://github.com/baizhiheizi/mixin_bot) is a Ruby gem (v2.3.0) providing a Ruby SDK and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) (Go) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) (Node) SDKs.

The gem bundles three components:

- **`MixinBot::API`** — REST SDK covering Safe UTXO transfers, Blaze messaging, the public asset catalog, NFTs/inscriptions, multisig, MVM helpers, and more.
- **`mixinbot` CLI** — Thor-based command-line wrapper for ad-hoc API exploration and scripted operations.
- **`MVM`** — optional Mixin Virtual Machine helpers (`lib/mvm/`) for Bridge, NFT, Scan, and Registry endpoints.

**Runtime requirements:** Ruby ≥ 3.2 (CI runs 3.2, 3.3, and 4.0). Bundler 2.5+ is recommended. The native `mixin` CLI in `PATH` is optional and only required by the experimental `encode_raw_transaction_native` / `decode_raw_transaction_native` helpers.

## Quick links

- [[Getting Started|Getting-Started]] — installation, configuration, first call
- [[Configuration|Configuration]] — credential model, keystores, multi-bot setup
- [[Architecture|Architecture]] — module composition and HTTP client
- [[API Reference|API-Reference]] — every domain module
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit
- [[CLI|CLI]] — `mixinbot` command reference
- [[Transactions|Transactions]] — envelope encoding and decoding
- [[Utils & Crypto|Utils-Crypto]] — address, crypto, encoder helpers
- [[MVM|MVM]] — Mixin Virtual Machine client
- [[Errors & Error Handling|Errors-Error-Handling]] — error hierarchy and retry policy
- [[Models|Models]] — response envelope and domain models
- [[Development|Development]] — tests, RuboCop, OpenSpec workflow

Source: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [README.md](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md), [mixin_bot.gemspec](https://github.com/baizhiheizi/mixin_bot/blob/main/mixin_bot.gemspec)
