## Installation

Install via Bundler in a project Gemfile:

```ruby
gem 'mixin_bot'
```

Then `bundle install`. Or install globally:

```bash
gem install mixin_bot
```

The gem ships an executable `mixinbot` (Thor-based CLI) and the runtime library. The separate `mixin` command-line tool is optional — it enables native `encode_raw_transaction_native` / `decode_raw_transaction_native` shortcuts but is not required.

## First call

Configure credentials through `MixinBot.configure` and read the bot profile:

```ruby
MixinBot.configure do
  self.app_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_private_key = '...'
  self.server_public_key = '...'
  self.spend_key = '...' # required for Safe API
end

MixinBot.api.me
MixinBot.api.assets
```

For a Safe transfer, `spend_key` is required ([`API::Transfer#create_transfer`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api/transfer.rb)):

```ruby
MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'Test payment',
  trace_id: SecureRandom.uuid
)
```

See [[Safe Pipeline|Safe-Pipeline]] for the explicit UTXO → build → verify → sign → submit sequence.

## Prerequisites

- Ruby >= 3.2
- Bundler 2.5+ recommended
- Optional `mixin` CLI binary for native encoder helpers
- ActiveSupport (pulled in transitively) — used for keyword-argument ergonomics

## Common commands

| Task | Command |
| --- | --- |
| Run default (tests + RuboCop) | `rake` |
| Offline tests (WebMock) | `rake test` |
| Live tests | `LIVE=1 rake test_live` (requires `test/config.yml`) |
| Go-SDK coverage check | `rake mixin_bot:api_coverage` |
| Build RDoc docs | `rake rdoc` |
| Build `.gem` | `rake build` |
| Publish to RubyGems | `rake publish` |
