## Installation

```ruby
gem 'mixin_bot'
```

Run `bundle install`, or install directly with `gem install mixin_bot`. The optional `mixin` CLI is only needed for native raw-transaction encoding helpers.

## First call

```ruby
require 'mixin_bot'
MixinBot.configure do
  self.app_id = 'app-uuid'
  self.session_id = 'session-uuid'
  self.session_private_key = 'private-key'
  self.server_public_key = 'server-key'
  self.spend_key = 'spend-key'
end
api = MixinBot.api
api.me
api.assets
```

Safe transfers require `spend_key`; `create_transfer` with keyword arguments follows the Safe pipeline.

## Prerequisites

Ruby >= 3.2 is required. Bundler 2.5+ is recommended.

## Common commands

| Command | Purpose |
|---|---|
| `rake` | Tests and RuboCop |
| `rake test` | Offline WebMock tests |
| `LIVE=1 rake test_live` | Live tests with `test/config.yml` |
| `rake mixin_bot:api_coverage` | Go SDK parity check |
| `rake rdoc` | Generate API documentation |
| `rake build` | Build the gem |
| `rake publish` | Publish to RubyGems |
