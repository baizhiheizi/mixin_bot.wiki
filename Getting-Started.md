## Installation

Add to your `Gemfile`:

```ruby
gem 'mixin_bot'
```

Then `bundle install`. Or install directly:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable. The `mixin` CLI is optional and only required for native encoding helpers.

## First call

Configure credentials and call the API:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id              = 'your-app-uuid'
  self.client_secret       = 'your-client-secret'
  self.session_id          = 'your-session-uuid'
  self.session_private_key = 'seed-or-full-ed25519-key'
  self.server_public_key   = 'pin-token-public-key'
  self.spend_key           = 'ed25519-spend-key'  # required for Safe transfers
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

See [[Configuration|Configuration]] for the full attribute list and key aliasing.

## Prerequisites

Ruby >= 3.2 (CI runs 3.2, 3.3, and 4.0). Bundler 2.5+ recommended, especially on Ruby 4. The optional `mixin` CLI in `PATH` is required for `MixinBot::API#encode_raw_transaction_native` / `#decode_raw_transaction_native` and the experimental `MixinBot::NodeCLI` helpers.

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default: run tests + RuboCop |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` | Live API tests (`LIVE=1 rake test`, requires `test/config.yml`) |
| `rake mixin_bot:api_coverage` | Compare against the Go SDK endpoint catalog |
| `rake rdoc` | Generate HTML docs into `doc/` |
| `rake build` | Build the `.gem` package |
| `rake publish` | Build and push to RubyGems |
