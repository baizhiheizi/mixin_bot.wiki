MixinBot is a Ruby SDK (gem version 2.3.0) and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs.

## Project overview

MixinBot provides a comprehensive Ruby interface for the Mixin Network: REST access to bot accounts, Safe UTXO transfers with Ed25519 spend-key signing, Blaze WebSocket messaging, network asset catalogs, inscriptions, multisig payments, transaction envelope encoding/decoding, and optional MVM (Mixin Virtual Machine) helpers. The `mixinbot` CLI exposes every public API method as a shell command, while the `MVM` module covers cross-chain bridging and EVM-style contract calls.

Runtime requirements:

- Ruby >= 3.2 (ActiveSupport, Faraday, EventMachine via Faye)
- Bundler 2.5+ recommended
- Optional: the native `mixin` CLI for kernel-transaction encoding helpers

## Quick links

[Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) covers installation and basic usage. [[Getting Started|Getting-Started]] walks through configuration and your first call. [[Architecture|Architecture]] explains how the modules compose. [[API Reference|API-Reference]] documents each domain.

## Feature map

| Area | Entry point | Wiki page |
|------|-------------|-----------|
| REST API | `MixinBot::API` | [[API Reference|API-Reference]] |
| Safe UTXO pipeline | `create_transfer`, `build_safe_transaction` | [[Safe Pipeline|Safe-Pipeline]] |
| Transaction envelope | `MixinBot::Transaction` | [[Transactions|Transactions]] |
| CLI | `mixinbot` executable | [[CLI|CLI]] |
| Utils & crypto | `MixinBot::Utils` | [[Utils & Crypto|Utils-Crypto]] |
| EVM helpers | `MVM` module | [[MVM|MVM]] |
| Errors | `MixinBot::APIError` hierarchy | [[Errors & Error Handling|Errors-Error-Handling]] |
