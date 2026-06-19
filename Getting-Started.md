## Installation

Add the gem to your `Gemfile`:

```ruby
gem 'mixin_bot'
```

Then run `bundle install`. To install without Bundler:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable and is compatible with Ruby 3.2, 3.3, and 4.0. The optional `mixin` CLI on `PATH` enables `MixinBot::API#encode_raw_transaction_native` and `#decode_raw_transaction_native` fallbacks.

## First call

Configure credentials with `MixinBot.configure`, then call the API. Safe transfers additionally require `spend_key`.

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id              = 'your-app-uuid'
  self.client_secret       = 'your-client-secret'
  self.session_id          = 'your-session-uuid'
  self.session_private_key = '...'
  self.server_public_key   = '...'
  self.spend_key           = '...'
end

api = MixinBot.api
api.me['full_name']
api.assets
```

A minimal Safe transfer:

```ruby
result = MixinBot.api.create_transfer(
  members:  '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:   '0.01',
  memo:     'payment',
  trace_id: SecureRandom.uuid
)
```

Multisig (2-of-3):

```ruby
MixinBot.api.create_safe_transfer(
  members:   %w[uuid-1 uuid-2 uuid-3],
  threshold: 2,
  asset_id:  '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:    '0.01'
)
```

## Prerequisites

- Ruby >= 3.2 (CI covers 3.2, 3.3, and 4.0).
- Bundler 2.5+ recommended, especially on Ruby 4.
- Optional `mixin` CLI on `PATH` for native transaction encoding helpers.

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default task: run tests + RuboCop. |
| `rake test` | Offline WebMock-backed test suite. |
| `rake test_live` / `LIVE=1 rake test` | Live API tests; requires `test/config.yml`. |
| `rake rubocop` | Lint only. |
| `rake mixin_bot:api_coverage` | Verify parity with the Go SDK endpoint catalog. |
| `rake rdoc` | Generate HTML docs into `doc/`. |
| `rake build` | Build the `.gem` package. |
| `rake publish` | Build and push to RubyGems. |

Run a single test file:

```bash
ruby -Itest -Ilib test/mixin_bot/some_test.rb
```

## Next steps

- [[Configuration]] — keystores and per-bot instances.
- [[Architecture]] — how the modules compose.
- [[Safe Pipeline]] — the underlying UTXO flow.
