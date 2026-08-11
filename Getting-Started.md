## Installation

Add the gem to a Gemfile and install dependencies:

```ruby
gem 'mixin_bot'
```

```bash
bundle install
```

For a system-wide installation, use:

```bash
gem install mixin_bot
```

Both paths install the `mixinbot` executable. The optional `mixin` binary is only needed for the native raw-transaction helpers.

## Prerequisites

- Ruby 3.2 or newer.
- Bundler 2.5 or newer is recommended, especially on Ruby 4.
- Credentials for the API operations being used. Safe transfers additionally require an Ed25519 `spend_key`.
- The `mixin` command in `PATH` only when using native transaction encoding or decoding.

## First call

Configure the global singleton, then call API methods:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id = 'your-app-uuid'
  self.session_id = 'your-session-uuid'
  self.session_private_key = '...'
  self.server_public_key = '...'
  self.spend_key = '...'
end

api = MixinBot.api
api.me
api.assets
```

A Safe transfer uses the same singleton and runs the complete UTXO pipeline:

```ruby
api.create_transfer(
  members: 'recipient-uuid',
  asset_id: 'asset-uuid',
  amount: '0.01',
  memo: 'payment',
  trace_id: SecureRandom.uuid
)
```

Use `create_safe_transfer` to make the Safe choice explicit.

## Common commands

| Command | Purpose |
| --- | --- |
| `rake` | Tests followed by RuboCop |
| `rake test` | Offline WebMock-backed suite |
| `rake test_live` | Run tests with `LIVE=1` and `test/config.yml` |
| `rake mixin_bot:api_coverage` | Check SDK parity catalog |
| `rake rdoc` | Generate `doc/` API documentation |
| `rake build` | Build the gem |
| `rake publish` | Build and push the gem |

Commands are defined in [`Rakefile`](https://github.com/baizhiheizi/mixin_bot/blob/main/Rakefile).
