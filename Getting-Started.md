## Installation

Add the gem to your `Gemfile`:

```ruby
gem 'mixin_bot'
```

Then run `bundle install`. Alternatively, install it directly with `gem install mixin_bot`. The gem ships the `mixinbot` executable; the native `mixin` CLI is optional and only needed for `encode_raw_transaction_native` / `decode_raw_transaction_native` helpers.

## First call

Configure credentials globally with `MixinBot.configure`, then call any domain method on `MixinBot.api`:

```ruby
require 'mixin_bot'

MixinBot.configure do
  self.app_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.client_secret = 'd9dc58107bacde671...'
  self.session_id = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.server_public_key = 'b0pjBUKI0Vp9K+NspaL....'
  self.session_private_key = '...'
  self.spend_key = '...'
end

profile = MixinBot.api.me
puts profile['full_name']

MixinBot.api.assets.each do |a|
  puts "#{a['symbol']}: #{a['balance']}"
end
```

The simplest Safe transfer uses `create_transfer`:

```ruby
MixinBot.api.create_transfer(
  members: '6ae1c7ae-1df1-498e-8f21-d48cb6d129b5',
  asset_id: '965e5c6e-434c-3fa9-b780-c50f43cd955c',
  amount: '0.01',
  memo: 'Payment for services',
  trace_id: SecureRandom.uuid
)
```

`create_transfer` requires `spend_key` in the configuration. Multi-recipient / threshold transfers pass `members:` as an array and `threshold:` as an integer.

#### Prerequisites

Ruby >= 3.2, Bundler 2.5+ recommended. The optional `mixin` CLI binary on `PATH` enables the native encoder/decoder fallback in `api.encode_raw_transaction_native` and `api.decode_raw_transaction_native`.

#### Common commands

| Task | Command |
|------|---------|
| Default (tests + RuboCop) | `rake` |
| Offline tests (WebMock) | `rake test` |
| Live API tests | `LIVE=1 rake test_live` |
| Go SDK parity check | `rake mixin_bot:api_coverage` |
| Generate RDoc HTML | `rake rdoc` |
| Build the .gem | `rake build` |
| Publish to RubyGems | `rake publish` |

Source: [lib/mixin_bot.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot.rb), [lib/mixin_bot/api/transfer.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/api/transfer.rb), [Rakefile](https://github.com/baizhiheizi/mixin_bot/blob/main/Rakefile).
