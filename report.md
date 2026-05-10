# Work Report: Utopia Messenger Extension for OpenClaw

## Phase 1 — Research & Setup

### Step 1: Clone OpenClaw repo & study structure ✅
- Cloned `https://github.com/openclaw/openclaw.git` into project directory
- Identified 42 extensions in `extensions/` directory
- Studied monorepo structure: pnpm workspaces, plugin SDK in `src/plugin-sdk/`, channel plugins in `src/channels/plugins/`

### Step 2: Analyze Telegram extension ✅
- Full analysis of `extensions/telegram/`: entry point, channel plugin, config, runtime
- Telegram plugin implements `ChannelPlugin<ResolvedTelegramAccount, TelegramProbe>` with full messaging stack
- Key patterns: runtime singleton, account resolution from config, gateway lifecycle (startAccount/stop), outbound delivery
- Also studied Nostr and IRC extensions as simpler templates — Nostr chosen as closest match (decentralized, WS-based, DM-only)

### Step 3: Review Utopia API docs ✅
- Confirmed API format: JSON-RPC POST to `http://{host}:{port}/api/1.0`
- Token passed in request body: `{ method, params, token }`
- WebSocket endpoint: `ws://{host}:{wsPort}/UtopiaWSS?token={token}`
- Incoming messages: type `newInstantMessage`, fields `pk` (sender pubkey), `text`, `nick`
- Outbound: `sendInstantMessage(to, text)` where `to` is pubkey or nickname

### Step 4: Set up local dev environment
- Status: IN PROGRESS
