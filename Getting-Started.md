## Installation

Add the gem to your `Gemfile`:

```ruby
gem 'mixin_bot'
```

Then:

```bash
bundle install
```

Or install directly:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable. The `mixin` CLI is optional and only required for `encode_raw_transaction_native` / `decode_raw_transaction_native` and the experimental `mixinbot node` subcommand.

## Configure credentials

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id = 'your-app-uuid'
  self.client_secret = 'your-client-secret'
  self.session_id = 'your-session-uuid'
  self.session_private_key = '...'
  self.server_public_key = '...'
  self.spend_key = '...'        # required for Safe transfers
end
```

`MixinBot::Configuration` accepts aliases: `client_id` → `app_id`, `private_key` → `session_private_key`, `pin_token` → `server_public_key`. 32-byte Ed25519 seeds are auto-expanded to 64-byte signing keys.

## First call

```ruby
api = MixinBot.api
api.me['full_name']
api.assets
```

## Safe transfer (recommended)

`create_transfer` with keyword arguments runs the Safe pipeline (UTXO select → build → verify → sign → submit):

```ruby
result = MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'payment',
  trace_id: SecureRandom.uuid
)
```

Multisig (2-of-3):

```ruby
MixinBot.api.create_safe_transfer(
  members: %w[uuid-1 uuid-2 uuid-3],
  threshold: 2,
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01'
)
```

## Prerequisites

- Ruby >= 3.2 (CI runs 3.2, 3.3, 4.0).
- Bundler 2.5+ recommended, especially on Ruby 4.
- Optional `mixin` CLI for native encoder helpers and `mixinbot node` subcommands.

## Common commands

| Task | Purpose |
|------|---------|
| `rake` | Default: run tests + RuboCop. |
| `rake test` | Offline test suite with WebMock stubs. |
| `rake test_live` / `LIVE=1 rake test` | Live API tests (requires `test/config.yml`). |
| `rake mixin_bot:api_coverage` | Check endpoint parity vs the Go SDK. |
| `rake rdoc` | Generate `doc/` RDoc HTML. |
| `rake rubocop` | RuboCop lint only. |
| `rake build` | Build `.gem` package. |
| `rake publish` | Build & push to RubyGems. |
