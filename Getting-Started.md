This page walks through installing the gem, configuring credentials, and issuing the first Mixin Network call.

## Installation

MixinBot ships as a standard Ruby gem and exposes the `mixinbot` executable.

```ruby
# Gemfile
gem 'mixin_bot'
```

```bash
bundle install
```

Or install directly:

```bash
gem install mixin_bot
```

The gem includes the `mixinbot` executable. The `mixin` CLI is optional — only needed when calling `MixinBot::API#encode_raw_transaction_native` or `#decode_raw_transaction_native`.

## First call

Configure credentials, then call the API through the global singleton or a dedicated instance.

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

### Safe transfer

Safe transfers require the spend key and run the full UTXO, build, verify, sign, submit pipeline.

```ruby
result = MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'payment',
  trace_id: SecureRandom.uuid
)
```

For multisig, pass an array of members and a threshold:

```ruby
MixinBot.api.create_transfer(
  members: %w[uuid-1 uuid-2 uuid-3],
  threshold: 2,
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01'
)
```

## Prerequisites

- **Ruby** >= 3.2 (CI covers 3.2, 3.3, and 4.0).
- **Bundler** 2.5+ recommended, especially on Ruby 4.
- Optional: the **`mixin`** CLI in `PATH` for native transaction encoders.

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Run tests and RuboCop (default task) |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` | Live API tests; requires `LIVE=1` and `test/config.yml` |
| `rake rubocop` | Run RuboCop only |
| `rake mixin_bot:api_coverage` | Verify Go SDK endpoint parity |
| `rake rdoc` | Generate HTML docs into `doc/` |
| `rake build` | Build the `.gem` package |
| `rake publish` | Build and push to RubyGems |

A single test file:

```bash
ruby -Itest -Ilib test/mixin_bot/some_test.rb
```
