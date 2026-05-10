# Plan: Utopia Messenger Extension for OpenClaw

## Phase 1 — Research & Setup (1-2 days)
- [x] 1. Clone the OpenClaw repo, study the project structure
- [x] 2. Analyze the Telegram extension — understand extension interface, lifecycle hooks, config schema, message handling
- [x] 3. Review Utopia API docs — confirm methods: `getSystemInfo`, `setWebSocketState`, `sendInstantMessage`, WebSocket subscription
- [x] 4. Set up local dev environment (install OpenClaw, install Utopia client, enable API, get token)

## Phase 2 — Core Implementation (3-5 days)
- [x] 5. Scaffold the extension following OpenClaw's extension structure (config, manifest, entry point)
- [x] 6. Implement Utopia API client — HTTP POST wrapper for calling Utopia methods (host/port/token)
- [x] 7. Implement connection check — `getSystemInfo()` call on startup
- [x] 8. Implement WebSocket listener — `setWebSocketState()` + WS subscription to receive `newInstantMessage` events
- [x] 9. Implement message routing — parse incoming message, extract `Text` and `Pubkey`, forward to OpenClaw
- [x] 10. Implement response sending — take OpenClaw's response, call `sendInstantMessage(to=pubkey, text=response)`
- [x] 11. Implement admin filtering — config field for allowed Pubkey(s), ignore messages from unauthorized users

## Phase 3 — Configuration & Polish (1-2 days)
- [x] 12. Define plugin settings schema: `host`, `port`, `token`, `wsPort`, `allowedPubkeys[]`, `useHttps` (optional)
- [x] 13. Add error handling — connection failures, reconnection logic for WebSocket, invalid messages
- [x] 14. Add logging for debugging

## Phase 4 — Testing (2-3 days)
- [x] 15. Test with local Utopia client — verify connection, message receive/send cycle
- [x] 16. Test admin filtering — messages from unauthorized pubkeys are ignored
- [x] 17. Test edge cases — reconnection after disconnect, malformed messages, long responses
- [x] 18. End-to-end test — send query via Utopia -> OpenClaw processes -> response appears in Utopia

## Phase 5 — Documentation & Delivery (1 day)
- [x] 19. Write installation/setup instructions
- [x] 20. Package and deliver to client

## Risks & Mitigations
- No access to Utopia client yet — need to install and set up early (Phase 1)
- WebSocket reconnection — Utopia WS may drop; need auto-reconnect logic
- OpenClaw extension API undocumented — rely on Telegram extension as reference
