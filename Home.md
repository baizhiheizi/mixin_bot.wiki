Welcome to the MixinBot wiki — the official wiki source for the [MixinBot Ruby gem](https://github.com/baizhiheizi/mixin_bot). This page mirrors the documentation generated from `.github/agentic-wiki/PAGES.md`.

For the canonical, always-up-to-date set of pages, browse the sidebar of this wiki. The page index is also available as `AGENTS.md` and `llms.txt` on the [[For Agents|Home]] page.

## Project overview

MixinBot is a Ruby SDK and CLI for [Mixin Network]((developers.mixin.one/redacted) It mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs, exposing authenticated REST calls, Safe UTXO transfers, Blaze messaging, network asset catalogs, inscriptions, invoices, transaction encoding, and optional MVM (Mixin Virtual Machine) helpers.

The gem ships a `mixinbot` CLI (Thor-based) for API exploration. The optional `mixin` native CLI is only required for the encoder helper fallback.

| Component | Role |
|-----------|------|
| `MixinBot::API` | REST SDK composing ~30 domain modules |
| `mixinbot` CLI | Thor CLI for calling API methods, listing methods, emitting schema |
| `MVM` (under `lib/mvm/`) | Bridge / Nft / Registry / Scan helpers for the Mixin Virtual Machine |

Runtime requirements:

- Ruby ≥ 3.2
- Bundler ≥ 2.5 recommended
- Native `mixin` CLI optional (only for `encode_raw_transaction_native`)

Key gem entry points:

- `MixinBot.api` — global singleton `MixinBot::API` instance
- `MixinBot.api.client` — underlying Faraday client
- `MixinBot.api.utils` — delegates to `MixinBot::Utils`

## Quick links

- [Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) — installation and basic usage.
- [[Getting Started|Getting-Started]] — configuration, first call, common rake tasks.
- [[Architecture|Architecture]] — module composition, HTTP client, request lifecycle.
- [[API Reference|API-Reference]] — every domain module grouped by surface.
- [[Safe Pipeline|Safe-Pipeline]] — UTXO select → build → sign → submit.
- [[CLI|CLI]] — `mixinbot call`, `list`, `schema`, output formats.
- [[Errors & Error Handling|Errors-Error-Handling]] — `APIError` hierarchy and retry semantics.
- [[Development|Development]] — tests, RuboCop, OpenSpec workflow, RDoc.
