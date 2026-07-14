Configuration is centralized in `MixinBot::Configuration`. All API surface — both the global `MixinBot.api` singleton and any dedicated `MixinBot::API.new(...)` instance — reads its credentials from a configuration object.

## Configuration object

`MixinBot::Configuration` is defined in [lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb). Its configurable attributes are:

| Attribute | Purpose | Default |
|-----------|---------|---------|
| `app_id` | Application UUID (`client_id`) | — |
| `client_secret` | OAuth client secret (optional) | — |
| `session_id` | Mixin session UUID (usually same as `app_id`) | — |
| `session_private_key` | Ed25519 private key used for JWT signing | — |
| `server_public_key` | Ed25519 server public key for PIN-token conversion | — |
| `spend_key` | Ed25519 spend private key (Safe UTXO transfers) | — |
| `pin` | PIN private key (defaults to `spend_key`) | `spend_key` |
| `api_host` | REST host | `api.mixin.one` |
| `blaze_host` | Blaze WebSocket host | `blaze.mixin.one` |
| `session_private_key_curve25519` | Derived on first read | — |
| `server_public_key_curve25519` | Derived on first read | — |
| `debug` | Enable Faraday request logging | `false` |

```ruby
MixinBot.configure do
  self.app_id              = '25696f85-...'
  self.session_id          = '25696f85-...'
  self.session_private_key = 'base64-encoded-Ed25519-key'
  self.server_public_key   = 'base64-or-hex-Ed25519-key'
  self.spend_key           = 'base64-Ed25519-seed-or-keypair'
end
```

`Configuration#valid?` requires `app_id`, `session_id`, `session_private_key`, and `server_public_key` to be present.

### Key aliasing

The constructor accepts both the MixinBot naming and the upstream Mixin names:

| Argument | Resolved to |
|---------|-------------|
| `app_id:` or `client_id:` | `app_id` |
| `session_private_key:` or `private_key:` | `session_private_key` |
| `server_public_key:` or `pin_token:` | `server_public_key` |

### Automatic format conversions

All four key writers (`session_private_key=`, `server_public_key=`, `spend_key=`, `pin=`) accept either:

- A 32-byte Ed25519 seed, which is expanded into a 64-byte keypair via `JOSE::JWA::Ed25519.keypair(seed)`.
- A pre-built 64-byte Ed25519 keypair.
- Either as Base64 or hex (the `decode_key` helper in `MixinBot::Utils::Decoder` normalizes both).

`server_public_key=` additionally derives `server_public_key_curve25519` when the input looks hex-encoded; otherwise it reuses the stored value.

### Keystores

The CLI accepts a JSON keystore via `-k` / `--keystore`. The path may be a file path or an inline JSON string. Required keys depend on the operation:

```json
{
  "app_id":              "25696f85-...",
  "client_id":           "25696f85-...",
  "session_id":          "25696f85-...",
  "session_private_key": "...",
  "private_key":         "...",
  "server_public_key":   "...",
  "pin_token":           "...",
  "spend_key":           "...",
  "client_secret":       "...",
  "pin":                 "..."
}
```

`setup_api_instance!` in [lib/mixin_bot/cli.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb) parses the keystore, calls `build_api_from_keystore`, and returns a fully configured `MixinBot::API` ready for `mixinbot call`.

### Multiple bots

The global `MixinBot.api` is a singleton. To manage multiple bots in one process, instantiate `MixinBot::API` directly:

```ruby
bot_a = MixinBot::API.new(app_id: '...', session_id: '...',
                          session_private_key: '...', server_public_key: '...',
                          spend_key: '...')
bot_b = MixinBot::API.new(app_id: '...', session_id: '...',
                          session_private_key: '...', server_public_key: '...',
                          spend_key: '...')

bot_a.me
bot_b.me
```

Each instance holds its own `MixinBot::Client`, so requests can be issued concurrently against different bots.
