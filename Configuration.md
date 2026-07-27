## Configuration object

`MixinBot::Configuration` ([lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)) holds credentials and connection settings.

Attributes:

| Field | Purpose |
|-------|---------|
| `app_id` | Bot application UUID |
| `client_secret` | OAuth client secret |
| `session_id` | Session UUID |
| `session_private_key` | Ed25519 session private key (seed or full key) |
| `server_public_key` | Pin token / server public key |
| `spend_key` | Ed25519 spend private key — required for Safe UTXO signing |
| `pin` | Optional PIN (often set equal to `spend_key`) |
| `api_host` | REST host (default `(api.mixin.one/redacted)`) |
| `blaze_host` | Blaze WebSocket host |
| `debug` | When `true`, enables Faraday request/response logging |

Convenience aliases:

- `client_id` → `app_id`
- `private_key` → `session_private_key`
- `pin_token` → `server_public_key`

The configuration object auto-converts key formats: a 32-byte Ed25519 seed is expanded into a 64-byte signing keypair, and Ed25519 keys are mapped to Curve25519 when needed for shared-key derivation.

`valid?` returns `true` only when `app_id`, `session_id`, `session_private_key`, and `server_public_key` are all present.

## Keystores

The CLI consumes a JSON keystore via `-k` / `--keystore`. The keystore holds the same fields as `MixinBot::Configuration` (e.g. `app_id`, `session_id`, `session_private_key`, `server_public_key`, `spend_key`, `client_secret`, `pin`). `setup_api_instance!` parses the JSON and turns it into an `API` instance scoped to that command.

```bash
mixinbot call me -k ~/.mixinbot/keystore.json
```

Without `-k`, the CLI falls back to the global `MixinBot.configure` credentials.

## Multiple bots

Create dedicated `MixinBot::API.new(...)` instances per bot instead of mutating the global singleton:

```ruby
bot_a = MixinBot::API.new(
  app_id: '...', session_id: '...',
  session_private_key: '...', server_public_key: '...',
  spend_key: '...'
)

bot_b = MixinBot::API.new(...)
```

Each instance carries its own `Configuration` and `MixinBot::Client`. This is the recommended pattern for processes that talk to multiple bots.

Source: [lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb), [lib/mixin_bot/cli.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb)
