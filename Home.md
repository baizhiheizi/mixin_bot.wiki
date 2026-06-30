Welcome to the **MixinBot** wiki — documentation for the Ruby SDK and CLI for [Mixin Network]((developers.mixin.one/redacted) Project overview

MixinBot (gem version 2.3.0) is a Ruby SDK that mirrors the official [bot-api-go-client](https://github.com/MixinNetwork/bot-api-go-client) and [bot-api-nodejs-client](https://github.com/MixinNetwork/bot-api-nodejs-client) SDKs. It bundles:

- A REST SDK (`MixinBot::API`) that composes ~30 domain modules covering users, assets, transfers, messaging, multisig, NFTs, inscriptions, withdrawals, and authentication.
- A Thor-based CLI (`mixinbot`) for shell-driven API exploration and operations.
- Optional MVM (Mixin Virtual Machine) helpers under `lib/mvm/` for cross-chain bridge, NFT, scan, and registry operations.

The gem requires **Ruby >= 3.2** (CI runs 3.2, 3.3, and 4.0) and recommends **Bundler 2.5+**. Optional: the `mixin` CLI in `PATH` for native encoder helpers.

The home for the project is [baizhiheizi/mixin_bot](https://github.com/baizhiheizi/mixin_bot) on GitHub. RDoc is published at [rubydoc.info/gems/mixin_bot]((www.rubydoc.info/redacted) Quick links

[Project README](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md) covers installation and basic usage. [[Getting Started|Getting-Started]] walks through configuration and your first call. [[Architecture|Architecture]] explains how the modules compose. [[API Reference|API-Reference]] documents each domain. [[CLI|CLI]] documents the `mixinbot` executable. [[Development|Development]] covers testing and linting.

For AI coding agents, two compact indexes are available: [[AGENTS.md|For-Agents#AGENTS.md]] (a drop-in `AGENTS.md` for your repo) and [[llms.txt|For-Agents#llms.txt]] (an [llmstxt.org]((llmstxt.org/redacted) sitemap).
