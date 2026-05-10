# Testing Guide

## Running Tests

From the OpenClaw repo root:

```bash
pnpm test -- --run extensions/utopia
```

## Test Summary

102 tests across 6 files, all passing.

| File                   | Tests | What it covers                                                      |
| ---------------------- | ----- | ------------------------------------------------------------------- |
| `utopia-api.test.ts`   | 16    | All API methods, SSL/HTTP URLs, error handling, timeout, response parsing |
| `utopia-bus.test.ts`   | 19    | WebSocket lifecycle, reconnect with exponential backoff, message dispatch, own-message filtering, whitespace filtering, malformed JSON, close behavior |
| `channel.test.ts`      | 38    | Plugin metadata, config delegation, security/DM policies, pairing, messaging/target resolution, outbound (chunker, delivery mode), status snapshots, gateway start/stop/logout |
| `types.test.ts`        | 19    | Account resolution from config, default values, edge cases (whitespace token, null accountId, name trimming), config field preservation |
| `config-schema.test.ts`| 8     | Zod schema validation, all dmPolicy values, type rejection, allowFrom entry types |
| `runtime.test.ts`      | 2     | Singleton set/get, replacement behavior                             |

## Test Details by Module

### utopia-api.test.ts (16 tests)

**buildWsUrl:**
- Builds HTTP WebSocket URL (`ws://`)
- Builds HTTPS WebSocket URL when SSL enabled (`wss://`)
- Uses custom host and port

**API calls:**
- `getSystemInfo` sends correct JSON-RPC request
- `getOwnContact` returns identity info (pk, nick)
- `sendInstantMessage` sends to correct recipient with text
- `getContactMessages` sends pk param and returns array
- `setWebSocketState` sends correct params (port, enablessl, notifications)
- `setWebSocketState` passes `enablessl` from config
- `setWebSocketState` accepts custom notifications filter
- Throws on HTTP error (non-200 status)
- Throws on API error in response body
- Throws on network error (fetch rejects)
- Uses HTTPS when SSL enabled
- Includes AbortSignal.timeout in request
- Returns `result` field only (not entire response body)

### utopia-bus.test.ts (19 tests)

- Verifies connection and gets identity on start (getSystemInfo, getOwnContact, setWebSocketState)
- Creates WebSocket connection on start
- Calls onConnect when WebSocket opens
- Dispatches incoming messages to onMessage callback
- Skips own messages (matching pk)
- Ignores non-newInstantMessage events
- Handles malformed WebSocket messages gracefully (reports via onError)
- Ignores messages with missing text, empty pk, or whitespace-only text
- Reply function sends message via sendInstantMessage API
- Reconnects on WebSocket close with exponential backoff (5s → 10s)
- Resets reconnect delay on successful connection
- Does not reconnect after close() is called
- sendDm delegates to sendInstantMessage
- Reports WebSocket errors via onError
- Caps reconnect delay at 60 seconds
- close() clears pending reconnect timer
- close() calls ws.close()
- Handles message with missing optional fields
- Works without optional callbacks (onConnect, onDisconnect, onError)

### channel.test.ts (38 tests)

**meta:** id, label, chatTypes, media capability
**config:** describeAccount, isConfigured (true/false), listAccountIds, resolveAccount, defaultAccountId, formatAllowFrom, resolveAllowFrom
**security:** resolveDmPolicy (allowlist, pairing default), normalizeEntry strips `utopia:` prefix
**pairing:** idLabel, normalizeAllowEntry
**messaging:** normalizeTarget, targetResolver (64-char hex validation), textChunkLimit, chunkerMode, chunker function, deliveryMode
**status:** buildChannelSummary (empty/running), buildAccountSnapshot (with/without runtime), probeAccount (unconfigured/success/HTTP error/network error)
**reload:** configPrefixes contains `channels.utopia`
**outbound.sendText:** throws when bus not running
**gateway:** startAccount throws when not configured, logoutAccount clears apiToken, logoutAccount no-op when no token, logoutAccount handles missing config

### types.test.ts (19 tests)

**listUtopiaAccountIds:** empty when no config, empty when no apiToken, returns default account, uses configured defaultAccount
**resolveDefaultUtopiaAccountId:** returns "default" when nothing configured, returns configured default, edge case with custom default
**resolveUtopiaAccount:** resolves with defaults, unconfigured when no token, custom host/port/wsPort, disabled when enabled=false, preserves allowFrom, whitespace-only apiToken is unconfigured, empty string apiToken is unconfigured, uses provided accountId, null accountId falls back to default, trims name, empty name returns undefined, preserves all config fields

### config-schema.test.ts (8 tests)

- Parses minimal valid config (empty object)
- Parses full config with all fields
- Rejects invalid dmPolicy value
- Accepts all valid dmPolicy values (pairing, allowlist, open, disabled)
- Rejects non-number port
- Rejects non-number wsPort
- Accepts numeric entries in allowFrom
- Rejects boolean in allowFrom

### runtime.test.ts (2 tests)

- getUtopiaRuntime returns runtime after setUtopiaRuntime
- setUtopiaRuntime replaces previous runtime
