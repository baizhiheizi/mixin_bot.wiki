## Installation

Add the gem to your `Gemfile` and run `bundle install`:

```ruby
gem 'mixin_bot'
```

Or install it directly:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable. A separate `mixin` CLI is **optional** - it is only consulted by `encode_raw_transaction_native` / `decode_raw_transaction_native` to shell out to a Go-based encoder when available.

## First call

Configure credentials globally and read your bot profile:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id              = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.client_secret       = '...'
  self.session_id          = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.server_public_key   = '...'
  self.session_private_key = '...'
  self.spend_key           = '...'   # required for Safe transfers
end

puts MixinBot.api.me['full_name']
puts MixinBot.api.assets.map { |a| a['symbol'] }
```

A minimal Safe transfer (requires `spend_key`):

```ruby
result = MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'Payment for services'
)
puts result['snapshot_id']
```

## Prerequisites

- Ruby >= 3.2 (per `gemspec`)
- Bundler 2.5+ recommended
- Optional: the `mixin` Go CLI for the native encoder helpers

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Default: run `test` + `rubocop` |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` (`LIVE=1 rake test`) | Live API tests; requires `test/config.yml` |
| `rake rubocop` | Run RuboCop linting |
| `rake mixin_bot:api_coverage` | Check Ruby SDK vs official Go SDK endpoint catalog |
| `rake rdoc` | Generate RDoc HTML into `doc/` |
| `rake build` | Build the `.gem` package |
| `rake install` | Build and install the gem locally |
| `rake publish` | Build and push to RubyGems |

Single-test invocation: `ruby -Itest -Ilib test/mixin_bot/some_test.rb`.

Source: [`Rakefile`](https://github.com/baizhiheizi/mixin_bot/blob/main/Rakefile), [`lib/mixin_bot.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb).
