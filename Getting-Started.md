## Installation

Add the gem to a Bundler-managed project:

```ruby
# Gemfile
gem 'mixin_bot'
```

Then run `bundle install`. The gem ships the `mixinbot` executable; the native `mixin` CLI is optional and only required by `encode_raw_transaction_native` / `decode_raw_transaction_native` fallbacks.

For a global install without Bundler:

```bash
gem install mixin_bot
```

After install, `mixinbot --help` lists available subcommands.

## First call

Configure credentials once and call any API method through the global singleton:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id               = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.client_secret        = 'd9dc58107bacde671...'
  self.session_id           = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.server_public_key    = 'b0pjBUKI0Vp9K+NspaL....'
  self.session_private_key  = '...'
  self.spend_key            = '...' # required for Safe API transfers
end

MixinBot.api.me
# => { "user_id" => "...", "full_name" => "...", ... }

MixinBot.api.assets
# => [{ "asset_id" => "...", "symbol" => "BTC", ... }, ...]
```

A minimal Safe transfer (requires `spend_key`):

```ruby
MixinBot.api.create_transfer(
  members:  '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:   '0.01',
  memo:     'Payment for services',
  trace_id: SecureRandom.uuid
)
```

## Prerequisites

- Ruby ≥ 3.2 (uses pattern matching shorthand and `Data.define`).
- Bundler 2.5+ recommended for development.
- Optional: `mixin` CLI binary on `$PATH` for the native encoder/decoder helpers in `MixinBot::API` and the experimental `mixinbot node` subcommand.

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default task: runs `test` then `rubocop`. |
| `rake test` | Offline test suite backed by WebMock stubs. |
| `LIVE=1 rake test_live` | Hits the live Mixin API; requires `test/config.yml`. |
| `rake mixin_bot:api_coverage` | Compares the Ruby SDK endpoint surface to the official Go SDK. |
| `rake rubocop` | Run RuboCop style checks. |
| `rake rdoc` | Generate RDoc HTML docs into `doc/`. |
| `rake build` | Build the `.gem` package. |
| `rake publish` | Build and push the gem to RubyGems. |
