# Utopia API Reference (as used by the plugin)

This document describes the Utopia client HTTP API methods used by the OpenClaw Utopia plugin.

Full Utopia API documentation: [https://u.is/docs/api.html](https://u.is/docs/api.html)

## Connection

All API calls are **JSON-RPC style POST requests** to:

```
http(s)://{host}:{port}/api/1.0
```

### Request format

```json
{
  "method": "methodName",
  "params": { ... },
  "token": "YOUR_API_TOKEN"
}
```

### Response format

Success:
```json
{
  "result": { ... },
  "resultExtraInfo": { ... }
}
```

Error:
```json
{
  "error": "error description"
}
```

### Timeout

All HTTP calls use a 30-second `AbortSignal.timeout` to prevent indefinite hangs.

---

## Methods

### getSystemInfo

Verify connectivity to the Utopia client. Used as a health check on startup and when probing account status.

**Request:**
```json
{
  "method": "getSystemInfo",
  "params": {},
  "token": "YOUR_TOKEN"
}
```

**Response:**
```json
{
  "result": {
    "buildAbi": "...",
    "buildNumber": "1.36",
    "netCoreRate": 0,
    "networkId": 102,
    "packetCacheMemory": 0,
    "uptime": 12345
  }
}
```

---

### getOwnContact

Get the bot's own identity (public key, nickname). Called on startup to identify own messages and record the bot's pubkey.

**Request:**
```json
{
  "method": "getOwnContact",
  "params": {},
  "token": "YOUR_TOKEN"
}
```

**Response:**
```json
{
  "result": {
    "avatarMd5": "",
    "firstName": "Bot",
    "lastName": "Name",
    "nick": "mybotname",
    "pk": "A1B2C3D4E5F6...64chars...ABCD",
    "status": "Available"
  }
}
```

---

### setWebSocketState

Enable WebSocket notifications so the client pushes events to the plugin.

**Request:**
```json
{
  "method": "setWebSocketState",
  "params": {
    "enabled": true,
    "port": 25000,
    "enablessl": false,
    "notifications": "newInstantMessage"
  },
  "token": "YOUR_TOKEN"
}
```

**Notes:**
- `port` is the WebSocket port the client will listen on
- `enablessl` should match `useSsl` in plugin config
- `notifications` filters which events are pushed; use `"all"` for debugging

---

### sendInstantMessage

Send a direct message to a user by their public key.

**Request:**
```json
{
  "method": "sendInstantMessage",
  "params": {
    "to": "RECIPIENT_PUBLIC_KEY",
    "text": "Hello from OpenClaw!"
  },
  "token": "YOUR_TOKEN"
}
```

**Notes:**
- `to` can be a public key (64-char hex) or a nickname
- Long messages are automatically chunked at 4000 characters by the plugin

---

### getContactMessages

Retrieve message history for a contact. Available in the API client but not actively used in the current plugin version.

**Request:**
```json
{
  "method": "getContactMessages",
  "params": {
    "pk": "CONTACT_PUBLIC_KEY"
  },
  "token": "YOUR_TOKEN"
}
```

**Response:**
```json
{
  "result": [
    {
      "id": 1,
      "dateTime": "2026-03-06T10:00:00",
      "file": null,
      "isIncoming": true,
      "messageType": 1,
      "nick": "alice",
      "pk": "SENDER_PK",
      "readDateTime": null,
      "receivedDateTime": "2026-03-06T10:00:00",
      "text": "Hello!"
    }
  ]
}
```

---

## WebSocket Subscription

### Connection URL

```
ws(s)://{host}:{wsPort}/UtopiaWSS?token={token}
```

Example: `ws://127.0.0.1:25000/UtopiaWSS?token=<UTOPIA_API_TOKEN>`

### Event format

```json
{
  "type": "newInstantMessage",
  "data": {
    "id": 42,
    "dateTime": "2026-03-06T10:00:00",
    "file": null,
    "messageType": 1,
    "nick": "alice",
    "pk": "SENDER_PUBLIC_KEY_64HEX",
    "readDateTime": null,
    "receivedDateTime": "2026-03-06T10:00:00",
    "text": "Hello bot!"
  }
}
```

### Event filtering (by the plugin)

The plugin only processes events where:
- `type` === `"newInstantMessage"`
- `data.pk` is not empty (sender identified)
- `data.pk` !== own public key (skip own messages)
- `data.text` is not empty/whitespace-only

### Reconnection behavior

| Attempt | Delay  |
| ------- | ------ |
| 1st     | 5s     |
| 2nd     | 10s    |
| 3rd     | 20s    |
| 4th     | 40s    |
| 5th+    | 60s    |

Delay resets to 5s after a successful WebSocket `open` event.
