## Configuration object

`MixinBot::Configuration` ([lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)) is the attribute store used by both the global singleton (`MixinBot.config`) and per-instance APIs (`MixinBot::API.new(...)`).

Attributes (`CONFIGURABLE_ATTRS`):

- `app_id` — application UUID
- `client_secret` — used for OAuth flows
- `session_id` — session UUID
- `session_private_key` — Ed25519 session key (seed or 64-byte)
- `server_public_key` — pin token / server public key
- `spend_key` — Ed25519 spend key for Safe UTXO signing
- `pin` — defaults to `spend_key` when unset
- `api_host` — defaults to `api.mixin.one`
- `blaze_host` — defaults to `blaze.mixin.one`
- `session_private_key_curve25519` / `server_public_key_curve25519` — derived internally
- `debug` — toggles Faraday response logging

Key aliases accepted at construction time:

- `client_id` → `app_id`
- `private_key` → `session_private_key`
- `pin_token` → `server_public_key`

Setters normalize keys via `MixinBot.utils.decode_key`. 32-byte Ed25519 seeds are expanded to 64-byte signing keys (`JOSE::JWA::Ed25519.keypair(seed).last`). 64-byte private keys also produce Curve25519 representations for encrypted flows.

## Keystores

The CLI loads JSON keystores via `-k` / `--keystore`. `CLI#setup_api_instance!` parses the file (or raw string), then constructs an `API` instance:

```json
{
  "app_id": "...",
  "client_id": "...",
  "session_id": "...",
  "session_private_key": "...",
  "private_key": "...",
  "server_public_key": "...",
  "pin_token": "...",
  "spend_key": "...",
  "client_secret": "...",
  "pin": "..."
}
```

Both legacy (`client_id`, `private_key`, `pin_token`) and canonical keys are honored. See [cli.rb#setup_api_instance!](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb) for the construction flow.

## Multiple bots

The global singleton (`MixinBot.api`) is convenient for one bot. To run multiple bots side-by-side, instantiate dedicated objects:

```ruby
bot_a = MixinBot::API.new(app_id: '...', session_id: '...', session_private_key: '...', server_public_key: '...', spend_key: '...')
bot_b = MixinBot::API.new(app_id: '...', session_id: '...', session_private_key: '...', server_public_key: '...', spend_key: '...')

bot_a.me
bot_b.assets
```

Each instance owns its `MixinBot::Configuration` and `MixinBot::Client`, so concurrent operations on different bots stay isolated.
