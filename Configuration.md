## Configuration object

[`MixinBot::Configuration`](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/configuration.rb) holds credentials and runtime settings. Attributes:

| Attribute | Default | Purpose |
| --- | --- | --- |
| `app_id` | — | Application (client) ID |
| `client_secret` | — | OAuth client secret |
| `session_id` | — | Session UUID |
| `session_private_key` | — | Ed25519 session private key |
| `server_public_key` | — | Ed25519 server (PIN token) public key |
| `spend_key` | — | Ed25519 spend key (Safe API only) |
| `pin` | `spend_key` | PIN key |
| `api_host` | `api.mixin.one` | REST API host |
| `blaze_host` | `blaze.mixin.one` | Blaze WebSocket host |
| `debug` | `false` | Enable Faraday logger |

Constructor aliases:

- `client_id` → `app_id`
- `private_key` → `session_private_key`
- `pin_token` → `server_public_key`

Each key setter calls `MixinBot.utils.decode_key` to handle Base64/hex input and expands 32-byte seeds into full 64-byte Ed25519 keypairs via `JOSE::JWA::Ed25519.keypair`. `server_public_key=` also derives the Curve25519 form (`pk_to_curve25519`) for PIN encryption.

## Keystores

The [`mixinbot` CLI](https://github.com/baizhiheizi/mixin_bot/blob/main/lib/mixin_bot/cli.rb) consumes a JSON keystore via `-k`/`--keystore` (path or inline JSON). `CLI#setup_api_instance!` reads the file, parses it, and constructs an `API` instance via `build_api_from_keystore`:

```bash
mixinbot call me -k keystore.json
```

Keystore fields: `app_id` (or `client_id`), `session_id`, `server_public_key` (or `pin_token`), `session_private_key` (or `private_key`), `spend_key`, `client_secret`, `pin`.

## Multiple bots

Configure as many bots as needed by creating dedicated `API` instances — global state stays intact:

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
bot2.create_transfer(...)
```

`MixinBot::API.new(**kwargs)` constructs a fresh `Configuration` when kwargs are supplied; otherwise it reuses `MixinBot.config` (the global singleton). Multi-bot use requires explicit per-instance construction.
