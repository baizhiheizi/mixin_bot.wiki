## Configuration object

`MixinBot::Configuration` ([lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)) stores bot credentials and runtime settings. Attributes are exposed via `attr_accessor` from a `CONFIGURABLE_ATTRS` list:

| Attribute | Description |
|-----------|-------------|
| `app_id` | Application ID (alias: `client_id`) |
| `client_secret` | OAuth client secret |
| `session_id` | Session user ID |
| `session_private_key` | Ed25519 session key (alias: `private_key`) |
| `server_public_key` | Server public key (alias: `pin_token`) |
| `spend_key` | Ed25519 spend key for the Safe API |
| `pin` | PIN key (defaults to `spend_key`) |
| `api_host` | API host (default `api.mixin.one`) |
| `blaze_host` | Blaze WebSocket host (default `blaze.mixin.one`) |
| `session_private_key_curve25519` | Derived Curve25519 form of the session key |
| `server_public_key_curve25519` | Derived Curve25519 form of the server key |
| `debug` | Enables Faraday response logging |

Key aliasing accepts both the canonical names and the historical aliases (`client_id`, `private_key`, `pin_token`) so legacy keystores still load.

Key setters (`session_private_key=`, `server_public_key=`, `spend_key=`, `pin=`) automatically decode Base64 or hex strings, expand 32-byte Ed25519 seeds into 64-byte keypairs, and compute the corresponding Curve25519 key for encryption. The result is a `Configuration` that is directly usable by `MixinBot::Client` and the JWT signer.

## Keystores

The CLI accepts a JSON keystore via `-k`/`--keystore` (or `--keystore <json>` for inline values). When supplied, `setup_api_instance!` ([lib/mixin_bot/cli.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb)) parses the file, accepts both camelCase and the legacy aliases (`app_id`/`client_id`, `session_private_key`/`private_key`, `server_public_key`/`pin_token`), and constructs a dedicated `MixinBot::API` instance with `MixinBot::API.new(**keystore)`.

The minimum fields the keystore must contain are `app_id`, `session_id`, `session_private_key`, and `server_public_key`. The `spend_key`, `client_secret`, and `pin` fields are optional and only required for Safe transfers and OAuth flows.

## Multiple bots

`MixinBot.api` returns a singleton bound to the global `MixinBot.config`, which is convenient for single-bot scripts. To run more than one bot in the same process, instantiate `MixinBot::API` directly — each instance carries its own `Configuration` and `Client`:

```ruby
bot1 = MixinBot::API.new(
  app_id: '...', session_id: '...',
  session_private_key: '...', server_public_key: '...'
)

bot2 = MixinBot::API.new(
  app_id: '...', session_id: '...',
  session_private_key: '...', server_public_key: '...'
)

bot1.me
bot2.me
```

The global `MixinBot.config` is only used when `MixinBot::API.new` is called with no arguments, so dedicated instances never accidentally read or mutate the global state.
