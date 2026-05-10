# Utopia Plugin — Architecture

## Overview

The Utopia plugin is a **channel extension** for OpenClaw that integrates the Utopia decentralized messenger. It follows the same extension architecture as Telegram, Discord, Nostr, and other channel plugins.

## File Structure

```
extensions/utopia/
├── index.ts                  # Entry point — registers plugin with OpenClaw
├── openclaw.plugin.json      # Plugin manifest
├── package.json              # ESM package, deps: ws, zod
├── README.md                 # User-facing setup instructions
└── src/
    ├── channel.ts            # ChannelPlugin implementation (core adapter)
    ├── config-schema.ts      # Zod schema for channels.utopia.* config
    ├── runtime.ts            # Runtime singleton accessor
    ├── types.ts              # Account resolution from config
    ├── utopia-api.ts         # HTTP API client (JSON-RPC)
    ├── utopia-bus.ts         # WebSocket bus for inbound messages
    ├── channel.test.ts       # Channel plugin tests (38 tests)
    ├── config-schema.test.ts # Config schema validation tests (8 tests)
    ├── runtime.test.ts       # Runtime singleton tests (2 tests)
    ├── types.test.ts         # Account resolution tests (19 tests)
    ├── utopia-api.test.ts    # API client tests (16 tests)
    └── utopia-bus.test.ts    # WebSocket bus tests (19 tests)
```

## Layer Diagram

```
┌─────────────────────────────────────────────────┐
│                   OpenClaw Core                  │
│        (plugin loader, message pipeline,         │
│         gateway, config, pairing, routing)        │
└──────────┬────────────────────────┬──────────────┘
           │  Plugin SDK interface  │
           │  (ChannelPlugin<T>)    │
┌──────────▼────────────────────────▼──────────────┐
│              index.ts (entry point)               │
│  1. setUtopiaRuntime(api.runtime)                 │
│  2. api.registerChannel({ plugin: utopiaPlugin }) │
└──────────┬────────────────────────────────────────┘
           │
┌──────────▼────────────────────────────────────────┐
│           channel.ts (ChannelPlugin adapter)       │
│                                                    │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │   config.*   │  │  security.*  │  │ pairing  │ │
│  │ listAccounts │  │ resolveDm    │  │ normalize│ │
│  │ resolve      │  │ Policy       │  │ approve  │ │
│  │ describe     │  │              │  │          │ │
│  └─────────────┘  └──────────────┘  └──────────┘ │
│                                                    │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────┐ │
│  │  messaging   │  │   outbound   │  │  status  │ │
│  │ normalize    │  │ sendText     │  │ probe    │ │
│  │ targetResolve│  │ chunker      │  │ snapshot │ │
│  │              │  │ deliveryMode │  │ summary  │ │
│  └─────────────┘  └──────────────┘  └──────────┘ │
│                                                    │
│  ┌────────────────────────────────────────────┐   │
│  │              gateway                        │   │
│  │  startAccount → launches UtopiaBus          │   │
│  │  logoutAccount → clears apiToken from config│   │
│  └────────────────────────────────────────────┘   │
└────────────┬───────────────────────────────────────┘
             │
     ┌───────▼───────┐          ┌───────────────────┐
     │  utopia-bus   │◄────────►│   utopia-api      │
     │  (WebSocket)  │          │   (HTTP JSON-RPC)  │
     │               │          │                    │
     │ • subscribe   │          │ • getSystemInfo    │
     │ • reconnect   │          │ • getOwnContact    │
     │ • dispatch    │          │ • setWebSocketState│
     │ • filter own  │          │ • sendInstantMsg   │
     └───────┬───────┘          └────────┬───────────┘
             │                           │
     ┌───────▼───────────────────────────▼───────────┐
     │           Utopia Desktop Client                │
     │  ┌─────────────┐      ┌────────────────────┐  │
     │  │ WS :25000   │      │ HTTP API :22659    │  │
     │  │ (events)    │      │ (JSON-RPC)         │  │
     │  └─────────────┘      └────────────────────┘  │
     └────────────────────────────────────────────────┘
```

## Data Flow

### Inbound (User → Bot)

```
1. User sends DM in Utopia client
2. Utopia client pushes WebSocket event:
   { type: "newInstantMessage", data: { pk, nick, text, ... } }
3. utopia-bus receives event, filters:
   - Skip own messages (pk === ownPublicKey)
   - Skip empty/whitespace text
   - Skip non-newInstantMessage events
4. utopia-bus calls onMessage(senderPubkey, senderNick, text, replyFn)
5. channel.ts gateway.startAccount.onMessage forwards to:
   runtime.channel.reply.handleInboundMessage({
     channel: "utopia",
     senderId: senderPubkey,
     chatType: "direct",
     chatId: senderPubkey,
     text: messageText,
     reply: replyFn
   })
6. OpenClaw processes message (security check, agent routing, AI response)
7. OpenClaw calls outbound.sendText → bus.sendDm → sendInstantMessage API
8. User receives reply in Utopia
```

### Outbound (Bot → User)

```
1. OpenClaw calls utopiaPlugin.outbound.sendText({ to, text, accountId })
2. Text goes through markdown table conversion (resolveMarkdownTableMode)
3. bus.sendDm(to, convertedText)
4. sendInstantMessage HTTP API call: POST { method: "sendInstantMessage", params: { to, text }, token }
5. Utopia client delivers message to recipient
```

## Security Model

The plugin supports four DM access policies, matching the OpenClaw standard:

| Policy      | Behavior                                                    |
| ----------- | ----------------------------------------------------------- |
| `pairing`   | Unknown senders get a pairing code; admin approves via CLI  |
| `allowlist`  | Only pubkeys in `allowFrom` config array can interact       |
| `open`      | Any Utopia user can send messages                           |
| `disabled`  | All inbound DMs are ignored                                 |

Pubkey normalization: the `utopia:` prefix is stripped for matching (case-insensitive).

## Key Design Decisions

1. **Nostr as template** — Chosen over Telegram because both are decentralized, DM-only, WebSocket-based channels. Simpler than Telegram (no groups, no media).

2. **Module-level activeBuses Map** — Active bus handles stored in a module-scoped `Map<string, UtopiaBusHandle>` so both `gateway.startAccount` and `outbound.sendText` can access them.

3. **Runtime singleton** — `setUtopiaRuntime()` / `getUtopiaRuntime()` pattern matches all other extensions. Avoids threading the runtime through every function.

4. **30s API timeout** — `AbortSignal.timeout(30_000)` on all HTTP calls prevents hanging when the Utopia client is unresponsive.

5. **Exponential backoff** — WebSocket reconnection: 5s → 10s → 20s → 40s → 60s (capped). Resets to 5s on successful connection.

6. **4000-char chunk limit** — Utopia messages have a practical length limit; long responses are chunked using OpenClaw's markdown chunker.

## Dependencies

| Package | Purpose                        |
| ------- | ------------------------------ |
| `ws`    | WebSocket client for Node.js   |
| `zod`   | Config schema validation       |

Both are runtime dependencies in `extensions/utopia/package.json`. The `openclaw` package is in `devDependencies` (resolved at runtime via jiti alias).

## Test Coverage

102 tests across 6 files:

| File                   | Tests | Covers                                                              |
| ---------------------- | ----- | ------------------------------------------------------------------- |
| `utopia-api.test.ts`   | 16    | All API methods, SSL, errors, timeout, response parsing             |
| `utopia-bus.test.ts`   | 19    | WS lifecycle, reconnect backoff, message dispatch, filtering, close |
| `channel.test.ts`      | 38    | Plugin meta, config, security, pairing, messaging, outbound, status, gateway |
| `types.test.ts`        | 19    | Account resolution, defaults, edge cases, config preservation       |
| `config-schema.test.ts`| 8     | Zod schema parsing, validation, policy values, type checks          |
| `runtime.test.ts`      | 2     | Singleton set/get, replacement                                      |
