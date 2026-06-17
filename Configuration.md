## Configuration object

`MixinBot::Configuration` ([lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)) stores every credential the SDK needs. Configure globally with a block, or instantiate per bot:

```ruby
MixinBot.configure do
  self.app_id               = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id           = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_private_key  = '...'
  self.server_public_key    = '...'
  self.spend_key            = '...'
end
```

### Configurable attributes

| Attribute | Purpose |
|-----------|---------|
| `app_id` | Bot application ID. |
| `client_secret` | OAuth client secret used by `MixinBot::API::Auth`. |
| `session_id` | Session UUID associated with the session key pair. |
| `session_private_key` | Ed25519 secret key used to sign access tokens. |
| `server_public_key` | Server's Ed25519 public key for PIN/TIP encryption. |
| `spend_key` | Ed25519 key for signing Safe UTXO transactions. |
| `pin` | PIN token; defaults to `spend_key` if unset. |
| `api_host` | API host. Default `api.mixin.one`. |
| `blaze_host` | Blaze WebSocket host. Default `blaze.mixin.one`. |
| `debug` | Enables the Faraday request/response logger. |

### Key aliasing

The constructor accepts friendly aliases to interoperate with the official Mixin dashboards:

- `client_id` → `app_id`
- `private_key` → `session_private_key`
- `pin_token` → `server_public_key`

### Automatic format conversion

Setters for `session_private_key`, `server_public_key`, `spend_key`, and `pin` call `MixinBot.utils.decode_key` and then:

- Promote a 32-byte Ed25519 seed to a 64-byte keypair via `JOSE::JWA::Ed25519.keypair(seed).last`.
- Derive the Curve25519 counterparts (`session_private_key_curve25519`, `server_public_key_curve25519`) used for PIN/TIP encryption.

The `valid?` predicate returns true only when `app_id`, `session_id`, `session_private_key`, and `server_public_key` are all present.

## Keystores

The CLI accepts a JSON keystore via `-k`/`--keystore`. The block in `setup_api_instance!` parses it (or aborts with `kind: :invalid_args`) and instantiates a fresh `MixinBot::API`:

```bash
mixinbot call me -k keystore.json
```

The keystore keys may use either canonical or alias names:

```json
{
  "app_id": "25696f85-b7b4-4509-8c3f-2684a8fc4a2a",
  "client_secret": "...",
  "session_id": "25696f85-b7b4-4509-8c3f-2684a8fc4a2a",
  "server_public_key": "...",
  "session_private_key": "...",
  "spend_key": "...",
  "pin": "..."
}
```

If `-k` is omitted, the CLI uses the global `MixinBot.api` singleton. When the argument is a path, the file is read; otherwise the raw string is parsed as JSON.

## Multiple bots

The global singleton is convenient but limits you to one credential set. Create dedicated instances to manage multiple bots in one process:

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

Each instance owns its own `MixinBot::Client` and Faraday connection, so concurrent bots use independent access-token signing keys.
