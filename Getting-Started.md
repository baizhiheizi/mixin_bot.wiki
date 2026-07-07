## Installation

Two install paths are supported. With Bundler, add the gem to your `Gemfile` and run `bundle install`:

```ruby
gem 'mixin_bot'
```

Or install directly:

```bash
gem install mixin_bot
```

The gem ships the `mixinbot` executable, which is the Thor-based CLI for ad-hoc API calls. The `mixin` binary is optional and only required for the experimental `mixinbot node` subcommands (helpers around the Go node toolchain) and the native transaction encoder fallback.

## First call

Configure credentials globally with `MixinBot.configure`, then call the API on the singleton returned by `MixinBot.api`:

```ruby
MixinBot.configure do |c|
  c.app_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  c.session_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  c.session_private_key = '...'
  c.server_public_key = '...'
end

MixinBot.api.me
# => { 'user_id' => '...', 'full_name' => '...', ... }

MixinBot.api.assets
# => [{ 'asset_id' => '...', 'symbol' => 'BTC', 'balance' => '0.0' }, ...]
```

A minimal Safe transfer looks like:

```ruby
MixinBot.configure do |c|
  # ...credential block from above...
  c.spend_key = '...'   # required for the Safe pipeline
end

MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'Test payment'
)
```

`create_transfer` will auto-detect legacy `opponent_id` calls and route them to the deprecated `create_legacy_transfer` path. See [[Safe Pipeline|Safe-Pipeline]] for the full multi-step API.

## Prerequisites

Ruby >= 3.2, Bundler 2.5+ recommended. The `mixin` Go CLI is optional and only used for the experimental `node` subcommands and as a fallback encoder. Most users will not need it.

## Common commands

The `Rakefile` exposes the default test + RuboCop run plus a small set of task aliases:

| Task | Purpose |
|------|---------|
| `rake` | Default: run tests and RuboCop |
| `rake test` | Offline test suite (WebMock stubs) |
| `rake test_live` | Live API tests (requires `test/config.yml`) |
| `rake mixin_bot:api_coverage` | Check Ruby SDK parity against the Go SDK endpoint catalog |
| `rake rubocop` | RuboCop lint |
| `rake rdoc` | Generate `doc/` (RDoc HTML) |
| `rake build` | Build the `.gem` package |
| `rake publish` | Build and push to RubyGems |
