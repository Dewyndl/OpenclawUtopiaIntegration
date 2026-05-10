# Utopia Channel Documentation (for OpenClaw docs site)

**Status:** Optional plugin (disabled by default).

[Utopia](https://u.is/) is a decentralized messenger with cryptocurrency support, running on its own blockchain. This channel enables OpenClaw to receive and respond to direct messages via the Utopia client's local HTTP API.

## Prerequisites

1. **Utopia Desktop Client** installed and running (API is available only in the PC version).
   - Download: [https://u.is/](https://u.is/)
2. **API access enabled** in the Utopia client settings.
   - See: [How to enable API access](https://udocs.gitbook.io/utopia-api/utopia-api/how-to-enable-api-access)

## Installation

### Onboarding (recommended)

- The onboarding wizard (`openclaw onboard`) and `openclaw channels add` list optional channel plugins.
- Selecting Utopia prompts you to install the plugin on demand.

### Manual install

```bash
openclaw plugins install @openclaw/utopia
```

Use a local checkout (dev workflows):

```bash
openclaw plugins install --link <path-to-openclaw>/extensions/utopia
```

Restart the Gateway after installing or enabling plugins.

## Quick Setup

### Step 1: Enable API in Utopia client

Open Utopia Desktop, go to **Settings > API**.

- Enable API access
- Set **Listen IP** to `127.0.0.1` (for local access)
- Note the **Port** (default: `22659`) and **Token**

### Step 2: Configure the plugin

```json
{
  "channels": {
    "utopia": {
      "enabled": true,
      "apiToken": "YOUR_UTOPIA_API_TOKEN",
      "host": "127.0.0.1",
      "port": 22659,
      "wsPort": 25000,
      "dmPolicy": "pairing"
    }
  }
}
```

Or use the CLI:

```bash
openclaw config set channels.utopia.enabled true
openclaw config set channels.utopia.apiToken "YOUR_UTOPIA_API_TOKEN"
openclaw config set channels.utopia.wsPort 25000
```

### Step 3: Start gateway and approve first DM

```bash
openclaw gateway
openclaw pairing list utopia
openclaw pairing approve utopia <CODE>
```

## Configuration Reference

| Key              | Type     | Default      | Description                                       |
| ---------------- | -------- | ------------ | ------------------------------------------------- |
| `apiToken`       | string   | required     | API token from Utopia client settings              |
| `host`           | string   | `127.0.0.1`  | Utopia client API host                             |
| `port`           | number   | `22659`      | Utopia client API port                             |
| `wsPort`         | number   | `25000`      | WebSocket port for receiving message notifications |
| `useSsl`         | boolean  | `false`      | Use HTTPS/WSS instead of HTTP/WS                   |
| `dmPolicy`       | string   | `pairing`    | DM access policy                                   |
| `allowFrom`      | string[] | `[]`         | Allowed sender public keys (64-char hex)            |
| `enabled`        | boolean  | `true`       | Enable/disable channel                             |
| `name`           | string   | -            | Display name for the account                       |
| `defaultAccount` | string   | `default`    | Default account ID for routing                     |

## Access Control

### DM Policies

- **pairing** (default): unknown senders get a pairing code; you approve via CLI.
- **allowlist**: only pubkeys in `allowFrom` can DM.
- **open**: any Utopia user can send messages (not recommended for production).
- **disabled**: ignore all inbound DMs.

### Allowlist example

```json
{
  "channels": {
    "utopia": {
      "apiToken": "YOUR_TOKEN",
      "dmPolicy": "allowlist",
      "allowFrom": [
        "A1B2C3D4E5F6A1B2C3D4E5F6A1B2C3D4E5F6A1B2C3D4E5F6A1B2C3D4E5F6A1B2",
        "F6E5D4C3B2A1F6E5D4C3B2A1F6E5D4C3B2A1F6E5D4C3B2A1F6E5D4C3B2A1F6E5"
      ]
    }
  }
}
```

### Finding your public key

In the Utopia client:

1. Open your profile.
2. Your public key (pk) is displayed — it is a 64-character hexadecimal string.

The `utopia:` prefix is accepted and normalized in `allowFrom` entries (e.g. `utopia:A1B2...` is equivalent to `A1B2...`).

## How It Works

### Architecture

```
Utopia Client (local)
  ├── HTTP API (:22659) ← Plugin sends outbound messages
  └── WebSocket (:25000) → Plugin receives inbound messages
         ↕
  OpenClaw Plugin (utopia-bus)
         ↕
  OpenClaw Message Pipeline
```

### Message Flow

**Inbound:** A user sends a DM in Utopia → the Utopia client delivers a WebSocket event (`newInstantMessage`) → the plugin forwards the text to OpenClaw's message pipeline.

**Outbound:** OpenClaw generates a response → the plugin calls `sendInstantMessage` on the Utopia HTTP API → the message is delivered to the user.

### Utopia API Methods Used

| Method               | Purpose                                |
| -------------------- | -------------------------------------- |
| `getSystemInfo`      | Verify connectivity (health check)     |
| `getOwnContact`     | Get the bot's public key and nickname   |
| `setWebSocketState`  | Enable WebSocket message notifications |
| `sendInstantMessage` | Send a DM reply to a user              |

Full API reference: [https://u.is/docs/api.html](https://u.is/docs/api.html)

### Reconnection

The WebSocket connection auto-reconnects on disconnect with exponential backoff (5 seconds initial, 60 seconds max). The delay resets on successful reconnection.

## Verifying the Connection

```bash
openclaw channels status --probe
```

This calls `getSystemInfo()` on the Utopia client to verify connectivity.

## Troubleshooting

### "Utopia API token not configured"

- Ensure `apiToken` is set in your config.
- Verify the token matches what is shown in Utopia Settings > API.

### "Utopia API HTTP error: 403"

- The API token is invalid or expired.
- Regenerate the token in Utopia Settings > API and update your config.

### WebSocket disconnects / keeps reconnecting

- Check that `wsPort` does not conflict with other services on the machine.
- Ensure the Utopia desktop client is running.
- The plugin reconnects automatically — check logs for the reconnect pattern.

### Not receiving messages

- Confirm `dmPolicy` is not `disabled`.
- If using `allowlist`, verify the sender's pubkey is in `allowFrom`.
- Try `dmPolicy: "open"` temporarily for debugging.
- Check that WebSocket notifications are enabled (the plugin calls `setWebSocketState` automatically).

### Not sending responses

- Check that the Utopia client is running and reachable at the configured `host:port`.
- Verify outbound connectivity and firewall rules.
- Look for errors in Gateway logs.

## Logout

```bash
openclaw channels logout utopia
```

This clears the `apiToken` from config. You will need to reconfigure the token to reconnect.

## Security

- Never commit API tokens to version control.
- Use `allowlist` or `pairing` policy for production deployments.
- The API token grants full access to your Utopia client — treat it as a secret.
- For local-only access, keep `host` set to `127.0.0.1`.

## Limitations

- Direct messages only (no group chats or channel posts).
- No media attachments (text messages only).
- Requires the Utopia desktop client running on the same machine (or network-accessible).
- API is not available on mobile versions of Utopia.
