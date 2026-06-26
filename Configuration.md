## Configuration object

`MixinBot::Configuration` ([lib/mixin_bot/configuration.rb](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb)) stores bot credentials and runtime settings. The `MixinBot.configure` block writes to a global singleton; per-instance configuration is constructed by passing kwargs to `MixinBot::API.new`.

Configurable attributes (from `CONFIGURABLE_ATTRS`):

| Attribute | Purpose |
|-----------|---------|
| `app_id` | Bot application ID |
| `client_secret` | OAuth client secret |
| `session_id` | Active session UUID |
| `session_private_key` | Ed25519 session private key (full 64-byte) |
| `server_public_key` | Mixin server public key |
| `spend_key` | Ed25519 spend private key (Safe API signing) |
| `pin` | Legacy TIP PIN key (defaults to `spend_key`) |
| `api_host` | REST host (default `api.mixin.one`) |
| `blaze_host` | Blaze WebSocket host (default `blaze.mixin.one`) |
| `debug` | Enable Faraday request/response logging |

**Key aliasing.** The constructor accepts legacy aliases: `client_id` -> `app_id`, `private_key` -> `session_private_key`, `pin_token` -> `server_public_key`.

**Automatic key conversion.** Setter methods (`session_private_key=`, `server_public_key=`, `spend_key=`, `pin=`) call `MixinBot.utils.decode_key` and then:

- Expand a 32-byte Ed25519 seed to a 64-byte keypair via `JOSE::JWA::Ed25519.keypair(seed).last`
- Derive the Curve25519 variant for `session_private_key` via `JOSE::JWA::Ed25519.sk_to_curve25519`
- Convert hex-encoded public keys to Curve25519 via `JOSE::JWA::Ed25519.pk_to_curve25519`

`Configuration#valid?` returns `true` only when `app_id`, `session_id`, `session_private_key`, and `server_public_key` are all present.

## Keystores

The CLI's `-k`/`--keystore` option accepts either a path to a JSON file or an inline JSON string. `CLI#setup_api_instance!` reads the file (or parses the inline payload) and builds an `API` instance via `build_api_from_keystore`, which maps the standard Mixin keystore schema onto `MixinBot::API.new` kwargs.

Example keystore (`~/.mixinbot/keystore.json`):

```json
{
  "app_id": "25696f85-b7b4-4509-8c3f-2684a8fc4a2a",
  "session_id": "25696f85-b7b4-4509-8c3f-2684a8fc4a2a",
  "session_private_key": "base64-ed25519-private-key",
  "server_public_key": "server-public-key",
  "spend_key": "base64-spend-key"
}
```

## Multiple bots

Each bot can hold its own configuration by instantiating `MixinBot::API.new(...)` with custom kwargs:

```ruby
bot1 = MixinBot::API.new(
  app_id: 'bot-1-app-id',
  session_id: 'bot-1-session-id',
  session_private_key: '...',
  server_public_key: '...'
)

bot2 = MixinBot::API.new(
  app_id: 'bot-2-app-id',
  session_id: 'bot-2-session-id',
  session_private_key: '...',
  server_public_key: '...'
)

bot1.me
bot2.me
```

Unlike the global `MixinBot.api` singleton, dedicated instances never mutate the shared configuration.
