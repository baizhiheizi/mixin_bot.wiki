## Installation

Two install paths are supported:

```ruby
# Bundler
gem 'mixin_bot'
```

```bash
bundle install
```

```bash
# Direct install
gem install mixin_bot
```

The gem ships the `mixinbot` executable (see [[CLI]]). The `mixin` CLI is **optional** and only required when you call `encode_raw_transaction_native` / `decode_raw_transaction_native`.

## First call

Configure credentials with `MixinBot.configure`, then call `MixinBot.api.me` and read assets:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id              = 'your-app-uuid'
  self.client_secret       = 'your-client-secret' # OAuth flows
  self.session_id          = 'your-session-uuid'
  self.session_private_key = '...' # seed or full Ed25519 private key; Base64 or hex
  self.server_public_key   = '...' # pin token / server public key
  self.spend_key           = '...' # Ed25519 spend private key (Safe UTXO signing)
end

MixinBot.api.me['full_name']
MixinBot.api.assets
```

A Safe transfer requires the `spend_key`:

```ruby
MixinBot.api.create_transfer(
  members:  '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:   '0.01',
  memo:     'payment',
  trace_id: SecureRandom.uuid
)
```

## Prerequisites

- Ruby ≥ 3.2 (CI runs 3.2, 3.3, 4.0).
- Bundler 2.5+ recommended, especially on Ruby 4.
- Optional: `mixin` CLI in `PATH` for the native transaction encoder helpers.
- Optional: WebMock is bundled for offline tests; Faraday HTTP adapter is implicit (Net::HTTP).

## Common commands

| Task | Command |
|------|---------|
| Default (tests + RuboCop) | `rake` |
| Offline test suite | `rake test` |
| Live API tests | `LIVE=1 rake test` (requires `test/config.yml`) |
| API parity vs Go SDK | `rake mixin_bot:api_coverage` |
| RDoc HTML | `rake rdoc` (writes `doc/`) |
| Build `.gem` | `rake build` |
| Publish to RubyGems | `rake publish` |

Single-file runs:

```bash
ruby -Itest -Ilib test/mixin_bot/some_test.rb
```
