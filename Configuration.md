## Configuration object

`MixinBot::Configuration` ([lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)) stores credentials and hosts. `MixinBot.configure { ... }` mutates the global singleton; `MixinBot::API.new(...)` builds a dedicated instance.

### Attributes

| Attribute | Purpose | Default |
|-----------|---------|---------|
| `app_id` | Application UUID | — |
| `client_secret` | OAuth client secret | — |
| `session_id` | Session UUID | — |
| `session_private_key` | Ed25519 session signing key | — |
| `server_public_key` | Pin token / server public key | — |
| `spend_key` | Ed25519 spend key for Safe UTXO signing | — |
| `pin` | PIN material (defaults to `spend_key`) | `spend_key` |
| `api_host` | REST host | `api.mixin.one` |
| `blaze_host` | Blaze WebSocket host | `blaze.mixin.one` |
| `debug` | Faraday response logging | `false` |

### Key aliasing

| Alias | Maps to |
|-------|---------|
| `client_id` | `app_id` |
| `private_key` | `session_private_key` |
| `pin_token` | `server_public_key` |

### Automatic conversions

When you assign a key, the setter runs `MixinBot.utils.decode_key` (accepts Base64, hex, raw), then:

- 32-byte Ed25519 seeds are expanded to 64-byte signing keys via `JOSE::JWA::Ed25519.keypair`.
- 64-byte session private keys also derive a Curve25519 variant for encryption (`session_private_key_curve25519`).
- 32-byte hex server public keys are converted to Curve25519 (`server_public_key_curve25519`).

## Keystores

The CLI consumes a JSON keystore via `-k` / `--keystore`. It can be a file path or inline JSON:

```json
{
  "app_id":              "...",
  "client_secret":       "...",
  "session_id":          "...",
  "session_private_key": "...",
  "server_public_key":   "...",
  "spend_key":           "...",
  "pin":                 "..."
}
```

`CLI#setup_api_instance!` parses the JSON and forwards it through `build_api_from_keystore`, which builds an `API` instance with the canonical attribute names. Without `-k`, the CLI uses `MixinBot.configure` credentials.

```bash
mixinbot call me -k ~/.mixinbot/keystore.json
```

## Multiple bots

`MixinBot::API.new(**kwargs)` constructs an isolated instance with its own `Configuration` and `Client`. Use this when one process manages several bots:

```ruby
bot_a = MixinBot::API.new(
  app_id:              '...',
  session_id:          '...',
  session_private_key: '...',
  server_public_key:   '...',
  spend_key:           '...'
)

bot_b = MixinBot::API.new(...) # separate configuration

bot_a.me
bot_b.me
```

This bypasses the global singleton returned by `MixinBot.api`.
