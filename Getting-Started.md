## Installation

Add to your Gemfile:

```ruby
gem 'mixin_bot'
```

Then `bundle install`. To install directly:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable. The `mixin` CLI is **optional** — needed only for the native encoder helpers `encode_raw_transaction_native` / `decode_raw_transaction_native`.

## First call

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id              = 'your-app-uuid'
  self.client_secret       = 'your-client-secret'  # OAuth flows
  self.session_id          = 'your-session-uuid'
  self.session_private_key = '...'   # seed or full Ed25519 key; Base64 or hex
  self.server_public_key   = '...'   # pin token / server public key
  self.spend_key           = '...'   # Ed25519 spend key for Safe UTXO signing
  # self.pin       = self.spend_key
  # self.api_host  = 'api.mixin.one'
  # self.blaze_host = 'blaze.mixin.one'
  # self.debug     = true            # Faraday response logging
end

api = MixinBot.api    # singleton, or MixinBot::API.new(...) for per-bot configs

api.me['full_name']
api.assets
api.network_asset('c6d0c728-2624-429b-8e0d-d9d19b6592fa')
```

## First Safe transfer

`create_transfer` with keyword arguments runs the Safe pipeline end-to-end (UTXO select → build → verify → sign → submit):

```ruby
result = MixinBot.api.create_transfer(
  members:  '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:   '0.01',
  memo:     'payment',
  trace_id: SecureRandom.uuid
)
```

For multisig, pass an array of members and a threshold:

```ruby
MixinBot.api.create_safe_transfer(
  members:   %w[uuid-1 uuid-2 uuid-3],
  threshold: 2,
  asset_id:  '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:    '0.01'
)
```

> **Note:** `spend_key` is required for any Safe signing flow. Without it, `build_safe_transaction` will refuse to run.

## Prerequisites

- Ruby ≥ 3.2 (CI matrix: 3.2, 3.3, 4.0)
- Bundler 2.5+ recommended on Ruby 4
- Optional: the `mixin` CLI on `PATH` for native `*_raw_transaction_native` helpers

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default — run tests + RuboCop |
| `rake test` | Offline suite (WebMock stubs) |
| `rake test_live` / `LIVE=1 rake test` | Live API tests (needs `test/config.yml`) |
| `rake mixin_bot:api_coverage` | Compare Ruby SDK endpoint catalog to the Go SDK |
| `rake rdoc` | Generate RDoc HTML into `doc/` |
| `rake build` | Build the `.gem` package |
| `rake publish` | Build & push to RubyGems |

See [[Development]] for the full developer workflow.
