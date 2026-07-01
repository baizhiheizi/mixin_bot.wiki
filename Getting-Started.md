## Installation

Add the gem to your `Gemfile`:

```ruby
gem 'mixin_bot'
```

Then run:

```bash
bundle install
```

Or install directly:

```bash
gem install mixin_bot
```

The gem ships a `mixinbot` executable. The optional native `mixin` CLI is only needed if you plan to use `mixinbot node` or the experimental encoder wrappers; it is not required for normal API or CLI usage. Source: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb).

## First call

Configure credentials once and use the global singleton:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id              = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id          = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_private_key = '...'
  self.server_public_key   = '...'
  self.spend_key           = '...' # required for Safe API
end

MixinBot.api.me        # bot profile
MixinBot.api.assets    # bot asset list
```

Send a minimal Safe transfer with `create_transfer` (which delegates to `create_safe_transfer` when no PIN is supplied). The `spend_key` is required for the Safe pipeline:

```ruby
MixinBot.api.create_transfer(
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  members:  '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  amount:   '0.01',
  memo:     'Hello from MixinBot',
  trace_id: SecureRandom.uuid
)
```

Source: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [api/transfer.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api/transfer.rb).

## Prerequisites

- Ruby **>= 3.2**.
- **Bundler 2.5+** recommended.
- Optional: the `mixin` CLI for the experimental `mixinbot node` subcommand and `encode_raw_transaction_native` / `decode_raw_transaction_native` helpers.

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default task — runs the test suite and RuboCop. |
| `rake test` | Offline test suite using WebMock stubs. |
| `rake test_live` (or `LIVE=1 rake test`) | Live API tests; requires `test/config.yml`. |
| `rake mixin_bot:api_coverage` | Checks Ruby SDK parity against the official Go SDK endpoint catalog. |
| `rake rubocop` | RuboCop lint. |
| `rake rdoc` | Generate HTML docs into `doc/`. |
| `rake build` | Build the `.gem` package. |
| `rake publish` | Build and push to RubyGems. |

Source: [CLAUDE.md](https://github.com/baizhiheizi/mixin_bot/blob/main/CLAUDE.md), [Rakefile](https://github.com/baizhiheizi/mixin_bot/blob/main/Rakefile).
