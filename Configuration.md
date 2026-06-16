## Configuration object

`MixinBot::Configuration` (`lib/mixin_bot/configuration.rb`) stores all bot credentials and runtime knobs. Configurable attributes:

| Attribute | Purpose |
|-----------|---------|
| `app_id` | Application UUID (alias `client_id`) |
| `client_secret` | OAuth client secret |
| `session_id` | Session UUID |
| `session_private_key` | Session Ed25519/RSA key (alias `private_key`) |
| `server_public_key` | Pin token / server pubkey (alias `pin_token`) |
| `spend_key` | Ed25519 spend private key (Safe UTXO signing) |
| `pin` | Defaults to `spend_key` if omitted |
| `api_host` | Defaults to `api.mixin.one` |
| `blaze_host` | Defaults to `blaze.mixin.one` |
| `debug` | Enables the Faraday response logger |

The setters automatically:

- Decode Base64 or hex keys via `MixinBot.utils.decode_key`.
- Expand 32-byte Ed25519 **seeds** to 64-byte full keypairs (`JOSE::JWA::Ed25519.keypair`).
- Compute `session_private_key_curve25519` and (for hex-encoded server keys) `server_public_key_curve25519` for X25519 operations.

```ruby
MixinBot.configure do
  self.app_id              = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_id          = '25696f85-b7b4-4509-8c3f-2684a8fc4a2a'
  self.session_private_key = '...'
  self.server_public_key   = '...'
  self.spend_key           = '...'
end
```

## Keystores

The CLI accepts a JSON keystore via `-k` / `--keystore` — either a file path or inline JSON with any of:
`app_id` (or `client_id`), `session_id`, `session_private_key` (or `private_key`), `server_public_key` (or `pin_token`), `spend_key`, `client_secret`, `pin`.

`CLI#setup_api_instance!` (`lib/mixin_bot/cli.rb`) parses the JSON and constructs a dedicated `MixinBot::API` instance:

```bash
mixinbot call me -k ~/.mixinbot/keystore.json
```

## Multiple bots

The global `MixinBot.api` is a singleton. For multiple bots in the same process, construct dedicated instances:

```ruby
bot_a = MixinBot::API.new(
  app_id: '...', session_id: '...',
  session_private_key: '...', server_public_key: '...', spend_key: '...'
)

bot_b = MixinBot::API.new(...) # separate configuration

bot_a.me
bot_b.me
```

Each instance holds its own `MixinBot::Configuration` and `MixinBot::Client`.
