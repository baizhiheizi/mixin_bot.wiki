## Project overview

MixinBot is a Ruby SDK (gem version 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs and exposes authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM helpers.

The gem is structured around:

- `MixinBot::API` — REST SDK composed of ~30 domain modules (`lib/mixin_bot/api.rb`).
- `mixinbot` CLI — Thor-based command surface for API exploration and operations.
- `MVM` — optional Mixin Virtual Machine helpers (`lib/mvm/`) for cross-chain bridging, NFT, registry, and explorer calls.

Requirements:

- Ruby ≥ 3.2 (CI runs 3.2, 3.3, 4.0).
- Bundler 2.5+ recommended.
- Optional: `mixin` CLI in `PATH` for the native encoder helpers (`encode_raw_transaction_native` / `decode_raw_transaction_native`).

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage.
- [[Getting Started|Getting-Started]] — configuration and first call.
- [[Architecture|Architecture]] — how the modules compose.
- [[API Reference|API-Reference]] — domain-by-domain API surface.
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit.
- [[CLI|CLI]] — `mixinbot` command reference.
- [[Transactions|Transactions]] — raw Safe transaction encoding.
- [[Errors & Error Handling|Errors-Error-Handling]] — exception hierarchy and retry policy.
- [API_COVERAGE.md](https://github.com/baizhiheizi/mixin_bot/blob/main/API_COVERAGE.md) — endpoint parity vs Go SDK.
- [CHANGELOG.md](https://github.com/baizhiheizi/mixin_bot/blob/main/CHANGELOG.md) — release history.
