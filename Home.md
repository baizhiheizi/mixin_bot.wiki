MixinBot is a Ruby SDK and command-line interface for Mixin Network. It packages authenticated REST calls, Safe UTXO transfers, Blaze messaging, asset and inscription operations, transaction encoding, and optional MVM helpers. The gem targets parity with the official Go and Node SDKs.

## Project overview

The public entry point is [`MixinBot`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb). It exposes a global configuration and API singleton, while [`MixinBot::API`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api.rb) also supports dedicated bot instances. The `mixinbot` executable provides non-interactive API and utility commands.

| Requirement | Details |
| --- | --- |
| Ruby | 3.2 or newer |
| Bundler | 2.5+ recommended |
| Optional binary | `mixin` for native raw-transaction encoding and decoding |
| Current gem | 2.3.0 |

## Quick links

- [[Getting Started|Getting-Started]] — installation, credentials, and a first Safe call
- [[Configuration]] — aliases, key conversion, keystores, and multiple bots
- [[Architecture]] — API composition and HTTP request lifecycle
- [[API Reference|API-Reference]] — domain methods and legacy boundaries
- [[Safe Pipeline|Safe-Pipeline]] — UTXO selection through submission
- [[CLI]] — scripting, schema discovery, and structured output

See the [project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) for the complete public usage overview.
