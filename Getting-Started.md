## Installation

Add the gem to a Bundler project:

```ruby
gem 'mixin_bot'
```

Then run `bundle install`. To install globally use `gem install mixin_bot`. The gem ships the `mixinbot` executable, which provides shell access to every public API method. The optional `mixin` command-line tool is only required for native helpers such as `encode_raw_transaction_native` and the `mixinbot node` subcommand.

## First call

Configure credentials and invoke the API:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_private_key = 'your-ed25519-private-key'
  self.server_public_key = 'server-public-key'
end

profile = MixinBot.api.me
assets  = MixinBot.api.assets
```

A minimal Safe transfer requires the `spend_key` in addition to the session credentials:

```ruby
MixinBot.api.create_transfer(
  pin: nil,
  members: 'recipient-user-uuid',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'first transfer',
  trace_id: SecureRandom.uuid
)
```

## Prerequisites

- Ruby >= 3.2
- Bundler 2.5+ recommended
- A Mixin bot with Ed25519 session keys
- Optional `mixin` CLI on `PATH` for native encoders

## Common commands

| Command | Purpose |
|---------|---------|
| `rake` | Run tests + RuboCop (default task) |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` | Live API tests (`LIVE=1 rake test_live`) |
| `rake mixin_bot:api_coverage` | Check Ruby SDK vs official Go SDK |
| `rake rdoc` | Generate HTML docs into `doc/` |
| `rake build` | Build `.gem` package |
| `rake publish` | Build and push to RubyGems |

CLI quick reference:

```bash
mixinbot version
mixinbot call me -k keystore.json
mixinbot list safe_
mixinbot schema -o json | jq
mixinbot utils call unique_uuid -d '{"a":"uuid1","b":"uuid2"}'
```
