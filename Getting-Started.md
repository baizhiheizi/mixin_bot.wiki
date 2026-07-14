This page covers installing the gem, configuring credentials, and making your first authenticated API call. The gem is shipped as `mixin_bot` on RubyGems; the CLI executable is `mixinbot`.

## Installation

Add to your `Gemfile` and use Bundler:

```ruby
gem 'mixin_bot'
```

Then run `bundle install`. Alternatively, install directly:

```bash
gem install mixin_bot
```

The install ships the `mixinbot` executable; nothing else is required for the Ruby API. The native `mixin` CLI is only needed for the experimental `encode_raw_transaction_native` / `decode_raw_transaction_native` helpers and for the `node` subcommand.

## First call

Configure credentials once globally, then call any API method:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id             = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id         = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_private_key = '...'
  self.server_public_key  = '...'
end

puts MixinBot.api.me['full_name']

assets = MixinBot.api.assets
assets.each { |a| puts "#{a['symbol']}: #{a['balance']}" }
```

For a Safe UTXO transfer you also need a `spend_key`:

```ruby
MixinBot.api.create_transfer(
  members:   '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id:  '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:    '0.01',
  memo:      'thanks',
  trace_id:  SecureRandom.uuid,
  spend_key: MixinBot.config.spend_key
)
```

The CLI equivalents:

```bash
mixinbot call me                  -k keystore.json
mixinbot transfer USER_ID -k keystore.json --asset ASSET_ID --amount 0.01
mixinbot pay  --members USER_ID --asset ASSET_ID --amount 0.01
```

### Prerequisites

- Ruby ≥ 3.2
- Bundler 2.5+ recommended
- Optional `mixin` CLI on `PATH` for the native encoder helpers and `mixinbot node`
- A Mixin bot keystore (`app_id`, `session_id`, `session_private_key`, `server_public_key`); add `spend_key` for Safe API

### Common commands

| Rake task | Purpose |
|-----------|---------|
| `rake` | Default — runs the test suite plus RuboCop |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` | Live API tests; requires `test/config.yml` (`LIVE=1 rake test`) |
| `rake mixin_bot:api_coverage` | Compare Ruby SDK against the Go SDK endpoint catalog |
| `rake rubocop` | Run RuboCop only |
| `rake rdoc` | Generate RDoc HTML under `doc/` |
| `rake build` | Build `.gem` package |
| `rake publish` | Build and push to RubyGems |
