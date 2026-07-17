## Overview

[MixinBot](https://github.com/baizhiheizi/mixin_bot) is a Ruby SDK (gem version 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) Go SDK and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) Node SDK.

The gem exposes authenticated REST calls, **Safe** UTXO transfers, Blaze WebSocket messaging, network asset catalog, inscriptions, invoices and mix addresses, transaction encoding/decoding, and an optional **MVM** (Mixin Virtual Machine) namespace.

Runtime requirements: Ruby >= 3.2 (CI runs 3.2, 3.3, 4.0); Bundler 2.5+ recommended. The optional `mixin` CLI binary enables native transaction encoding/decoding helpers and the experimental `mixinbot node` subcommand.

## Components

- `MixinBot::API` — REST SDK composing ~30 domain modules (Transfer, Transaction, Blaze, Me, User, Asset, NetworkAsset, Multisig, Inscription, Withdraw, ...).
- `mixinbot` — Thor-based CLI for API exploration and operations.
- `MVM` — optional helpers under `lib/mvm/` (Bridge, Nft, Scan, Registry).

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage.
- [[Getting Started|Getting-Started]] — install, configure, and make your first call.
- [[Architecture|Architecture]] — module composition and HTTP client lifecycle.
- [[API Reference|API-Reference]] — every public method, grouped by domain.
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit.
- [[CLI|CLI]] — `mixinbot call`/`list`/`schema` and keystore flow.
- [API_COVERAGE.md](https://github.com/baizhiheizi/mixin_bot/blob/main/API_COVERAGE.md) — Go SDK parity map.
- [CHANGELOG.md](https://github.com/baizhiheizi/mixin_bot/blob/main/CHANGELOG.md) — breaking changes and deprecations.

## Layout

| Library | Purpose |
|---------|---------|
| `MixinBot::Client` | Faraday HTTP client (JSON, retries, optional debug logging). |
| `MixinBot::Configuration` | Credentials and host settings. |
| `MixinBot::Utils` | Crypto, JWT, encoding, address and UUID helpers. |
| `MixinBot::Transaction` | Encode/decode raw Safe transactions. |
| `MixinBot::MixAddress` | Parse/build `MIX...` addresses; ghost-key derivation. |
| `MixinBot::Invoice` | `MIN...` payment invoices. |
| `MixinBot::UrlScheme` | `(redacted) deep links. |
| `MixinBot::Computer` | Mixin Computer HTTP API (separate host). |
| `MixinBot::BotAuth` | Sign bot-platform requests. |
| `MixinBot::Monitor` | YAML monitor messages and retry policy. |
| `MVM` | Bridge / Nft / Scan / Registry helpers. |
