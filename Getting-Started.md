## Installation

MixinBot ships as a standard Ruby gem. Two install paths are supported:

```ruby
# Gemfile
gem 'mixin_bot'
```

```bash
$ bundle install
```

Or install directly:

```bash
$ gem install mixin_bot
```

The gem ships the `mixinbot` executable and supports an optional native `mixin` CLI for the encoder fallback (`encode_raw_transaction_native` / `decode_raw_transaction_native`).

## First call

Configure credentials once via the global configuration block, then reach for `MixinBot.api`:

```ruby
MixinBot.configure do
  self.app_id              = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id          = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.server_public_key   = 'b0pjBUKI0Vp9K+NspaL...'
  self.session_private_key = '...'
  self.spend_key           = '...' # required for Safe transfers
end

profile = MixinBot.api.me
assets  = MixinBot.api.assets
```

A Safe transfer is a one-liner — `create_transfer` handles UTXO selection, transaction building, signing, and submission:

```ruby
result = MixinBot.api.create_transfer(
  members:  ['6ae1c7ae-1df1-498e-8f21-d48cb6d129b5'],
  threshold: 1,
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount:   '0.01',
  memo:     'Payment for services',
  trace_id: SecureRandom.uuid
)
```

The `spend_key` must be configured (or passed per-call) — see [[Configuration|Configuration#Keystores]].

## Prerequisites

- **Ruby ≥ 3.2** with Bundler 2.5+
- An active Mixin Network app (app_id, session_id, session_private_key, server_public_key)
- For Safe transfers: an Ed25519 spend key
- Optional: the native `mixin` CLI in `PATH` for the encoder fallback

## Common commands

| Task | Command |
|------|---------|
| Run tests + RuboCop (default) | `rake` |
| Offline test suite | `rake test` |
| Live network tests | `LIVE=1 rake test_live` (requires `test/config.yml`) |
| Check API parity vs Go SDK | `rake mixin_bot:api_coverage` |
| Generate HTML docs | `rake rdoc` (output in `doc/`) |
| Build gem | `rake build` |
| Publish to RubyGems | `rake publish` |
| Lint only | `rake rubocop` |
