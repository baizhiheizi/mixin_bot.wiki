Welcome to the **MixinBot** wiki — a Ruby SDK (gem 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) The gem mirrors the official Go (`bot-api-go-client`) and Node (`bot-api-nodejs-client`) SDKs and exposes the full surface area: authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM helpers.

## Project overview

MixinBot bundles three layers in a single gem:

- **REST SDK** — `MixinBot::API` composes ~40 domain modules (Me, User, Asset, Transfer, Transaction, Message, Blaze, Multisig, NetworkAsset, Inscription, Pin, Tip, App, Code, RPC, ComputerApi, ...) through Ruby `include`. Every endpoint has both `safe_*` (Safe UTXO API, preferred) and `legacy_*` (deprecated) variants.
- **CLI** — a Thor-based `mixinbot` executable offering `call`, `list`, `schema`, and `utils call/list` for ad-hoc API work.
- **MVM helpers** — optional Mixin Virtual Machine bindings under `lib/mvm/` for cross-chain bridges, NFTs (ERC-721/1155), and contract registry queries.

Ruby runtime requirements: **Ruby ≥ 3.2**, Bundler 2.5+ recommended, optional native `mixin` CLI for the encoder fallback.

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage
- [[Getting Started|Getting-Started]] — configuration and your first call
- [[Architecture|Architecture]] — module composition and request lifecycle
- [[API Reference|API-Reference]] — every domain module
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit
- [Mixin Network docs]((developers.mixin.one/redacted) — upstream protocol reference
