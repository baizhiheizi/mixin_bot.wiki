Install MixinBot, configure credentials, and run your first call.

## Installation

Two install paths are supported:

**Bundler** — add to your `Gemfile` and run `bundle install`:

```ruby
gem 'mixin_bot'
```

**Direct install** — install globally with the `gem` command:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable. The `mixin` CLI is optional and only required for native encoder helpers (`encode_raw_transaction_native` / `decode_raw_transaction_native`, experimental `mixinbot node` subcommands).

## First call

Configure credentials with `MixinBot.configure` and call the API:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id = 'your-app-uuid'
  self.client_secret = 'your-client-secret'
  self.session_id = 'your-session-uuid'
  self.session_private_key = '...'
  self.server_public_key = '...'
  self.spend_key = '...'   # required for Safe UTXO transfers
end

api = MixinBot.api
api.me['full_name']
api.assets
```

Minimal Safe transfer (requires `spend_key`):

```ruby
result = MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'payment',
  trace_id: SecureRandom.uuid
)
```

The `create_transfer` keyword form runs the full Safe pipeline (UTXO select → build → verify → sign → submit). To force the legacy `POST /transfers` shape, pass a PIN string and `opponent_id:` — this is deprecated and warns once.

## Prerequisites

- **Ruby** >= 3.2 (CI runs 3.2, 3.3, and 4.0).
- **Bundler** 2.5+ recommended, especially on Ruby 4.
- Optional: the `mixin` CLI in `PATH` for `encode_raw_transaction_native` / `decode_raw_transaction_native` and the experimental `mixinbot node` subcommands.

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default: run `rake test` + RuboCop. |
| `rake test` | Offline test suite using WebMock stubs. |
| `rake test_live` (or `LIVE=1 rake test`) | Live API tests (requires `test/config.yml`). |
| `rake mixin_bot:api_coverage` | Check Ruby SDK parity against the Go SDK endpoint catalog. |
| `rake rdoc` | Generate `doc/` (RDoc HTML docs). |
| `rake build` | Build the `.gem` package. |
| `rake publish` | Build and push to RubyGems. |
