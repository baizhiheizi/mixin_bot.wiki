## Installation

Add the gem to your `Gemfile` and install with Bundler:

```ruby
gem 'mixin_bot'
```

```bash
bundle install
```

Or install it directly with RubyGems:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable — see [[CLI]]. The native `mixin` CLI is optional and only needed by the experimental native encoder helpers.

## First call

Configure credentials with `MixinBot.configure`, then call `MixinBot.api`:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id = 'your-app-uuid'
  self.session_id = 'your-session-uuid'
  self.session_private_key = '...' # seed or full Ed25519 private key (Base64 or hex)
  self.server_public_key = '...'   # pin token / server public key
  self.spend_key = '...'           # Ed25519 spend private key — required for Safe transfers
end

api = MixinBot.api
api.me['full_name']
api.assets
```

A minimal Safe transfer (UTXO select → build → sign → submit):

```ruby
result = MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'payment',
  trace_id: SecureRandom.uuid
)
```

Safe transfers require a configured `spend_key`. See [[Safe Pipeline]] for the full pipeline and [[Configuration]] for key aliasing rules.

## Prerequisites

- Ruby ≥ 3.2 (CI covers 3.2, 3.3, and 4.0)
- Bundler 2.5+ recommended, especially on Ruby 4
- Optional: native `mixin` CLI in `PATH` for the experimental native transaction encoders

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default — runs tests + RuboCop |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` / `LIVE=1 rake test` | Live API tests; requires `test/config.yml` |
| `rake mixin_bot:api_coverage` | Check Ruby SDK parity against `bot-api-go-client` |
| `rake rubocop` | RuboCop lint |
| `rake rdoc` | Generate RDoc HTML into `doc/` |
| `rake build` | Build the `.gem` package |
| `rake publish` | Build & push to RubyGems |

Source: [README.md](https://github.com/baizhiheizi/mixin_bot/blob/main/README.md), [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [Rakefile](https://github.com/baizhiheizi/mixin_bot/blob/main/Rakefile)
