## Configuration object

`MixinBot::Configuration` stores credentials and hosts: `app_id`, `client_secret`, `session_id`, `session_private_key`, `server_public_key`, `spend_key`, `pin`, `api_host`, `blaze_host`, and `debug`. API and Blaze hosts default to `api.mixin.one` and `blaze.mixin.one`. Required session configuration is checked by `valid?`.

Aliases are accepted: `client_id` maps to `app_id`, `private_key` to `session_private_key`, and `pin_token` to `server_public_key`. Ed25519 seeds are expanded to signing keys; keys are decoded from supported encodings and converted to Curve25519 forms when encryption requires it.

## Keystores

The CLI accepts a JSON keystore with `-k` or `--keystore`. Its setup flow loads credential fields and creates the configured `MixinBot::API` instance before dispatching a command. Keep keystore files private.

## Multiple bots

Use the global singleton for one bot, or create isolated instances:

```ruby
bot_a = MixinBot::API.new(app_id: 'a', session_id: 's', session_private_key: 'k', server_public_key: 'p', spend_key: 'x')
bot_b = MixinBot::API.new(app_id: 'b', session_id: 's', session_private_key: 'k', server_public_key: 'p', spend_key: 'x')
bot_a.me
bot_b.me
```
