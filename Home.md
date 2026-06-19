## Project overview

[MixinBot](https://github.com/baizhiheizi/mixin_bot) is a Ruby gem (version 2.3.0) and Thor-based CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) Go SDK and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) Node SDK and targets full endpoint parity (see `rake mixin_bot:api_coverage`).

The gem ships three layers:

- **`MixinBot::API`** — a REST SDK composed of ~40 domain modules covering Safe UTXO transfers, Blaze WebSocket messaging, multisig, inscriptions, network asset catalogs, withdrawals, encrypted conversations, and OAuth/PIN/TIP flows.
- **`mixinbot` CLI** — a Thor command set for ad-hoc API exploration, including `mixinbot call METHOD`, `mixinbot list [FILTER]`, and `mixinbot schema -o json`.
- **`MVM`** — optional Mixin Virtual Machine helpers under [lib/mvm/](https://github.com/baizhiheizi/mixin_bot/tree/main/lib/mvm) for Bridge, NFT, Registry, and Scan RPC calls plus standard contract ABIs.

Runtime requirements: Ruby >= 3.2, Bundler 2.5+, Faraday, EventMachine (for Blaze), and optionally the `mixin` CLI for native transaction encoding.

## Quick links

- [[Getting Started|Getting-Started]] — install, configure, and make your first call.
- [[Configuration]] — credentials, key conversion, keystores, multiple bots.
- [[Architecture]] — module composition, HTTP client, request lifecycle.
- [[API Reference|API-Reference]] — every public method by domain.
- [[Safe Pipeline]] — UTXO select → build → verify → sign → submit.
- [[CLI]] — `mixinbot` command reference.
- [[Transactions]] — `MixinBot::Transaction` envelope, encoder, decoder.
- [[Utils & Crypto|Utils-Crypto]] — Address, Crypto, Encoder, Decoder helpers.
- [[MVM]] — Mixin Virtual Machine helpers and ABIs.
- [[Errors & Error Handling|Errors-Error-Handling]] — error hierarchy, retries, throttling.
- [[Models]] — response envelopes and domain models.
- [[Development]] — tests, RuboCop, OpenSpec workflow, RDoc.

## Source map

- [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb) — top-level namespace, `MixinBot.api`, `MixinBot.configure`, `MixinBot.utils`.
- [lib/mixin_bot/api.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb) — `MixinBot::API` and module includes.
- [README.md](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — usage examples and CLI table.
- [CHANGELOG.md](https://github.com/baizhiheizi/mixin_bot/blob/main/CHANGELOG.md) — breaking changes and deprecations.

## Release & CI

Publishing is automated via [GitHub Actions trusted publishing]((guides.rubygems.org/redacted) when a `vX.Y.Z` tag is pushed to `main`. CI runs the WebMock-based suite on Ruby 3.2, 3.3, and 4.0, plus RuboCop and the API coverage parity check.

## License

MIT — see [MIT-LICENSE](https://github.com/baizhiheizi/mixin_bot/blob/main/MIT-LICENSE).
