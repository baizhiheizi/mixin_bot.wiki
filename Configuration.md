## Configuration object

`MixinBot::Configuration` stores bot credentials and runtime settings. It accepts these keyword arguments (see [`lib/mixin_bot/configuration.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)):

| Attribute | Purpose | Default |
|-----------|---------|---------|
| `app_id` | Bot application UUID | - |
| `client_secret` | OAuth client secret | - |
| `session_id` | Session UUID | - |
| `session_private_key` | Ed25519 (64 bytes) or RSA private key | - |
| `server_public_key` | Server public key for encryption | - |
| `spend_key` | Ed25519 spend key for Safe transfers | - |
| `pin` | PIN key (defaults to `spend_key`) | `spend_key` |
| `api_host` | REST API host | `api.mixin.one` |
| `blaze_host` | Blaze WebSocket host | `blaze.mixin.one` |
| `debug` | Enable Faraday request logging | `false` |

Key aliasing is automatic: `client_id` -> `app_id`, `private_key` -> `session_private_key`, `pin_token` -> `server_public_key`. The setters also convert raw formats: a 32-byte Ed25519 seed is expanded to a 64-byte keypair via `JOSE::JWA::Ed25519.keypair`, and `server_public_key` is additionally converted to its Curve25519 form for X25519 key agreement when the input is hex-encoded.

`Configuration#valid?` returns `true` only when `app_id`, `session_id`, `session_private_key`, and `server_public_key` are all present.

## Keystores

The CLI accepts a JSON keystore via `-k` / `--keystore`. The file (or inline string) is parsed in [`lib/mixin_bot/cli.rb`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb) and forwarded to `MixinBot::API.new` with the same key-aliasing rules:

```json
{
  "app_id": "25696f85-...",
  "session_id": "25696f85-...",
  "session_private_key": "...",
  "server_public_key": "...",
  "spend_key": "..."
}
```

```bash
mixinbot call me -k keystore.json
```

The internal `setup_api_instance!` flow sets `config.api_host` from the `-a` flag, then either builds an `API` from the keystore or falls back to the global singleton.

## Multiple bots

The global `MixinBot.api` is a singleton. To run several bots side-by-side, instantiate dedicated `API` objects - each carries its own `Configuration` and `Client`:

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
bot2.assets
```

The constructor takes the same keyword set as `Configuration.new` and stores it on the new instance; reads via `MixinBot.api` and reads via a dedicated instance never cross-contaminate.
