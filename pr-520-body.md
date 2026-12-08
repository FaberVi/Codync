## Summary

Mitigation for #508 (Codync chat/memory/routines/team/connectors MCP tools vanish while the conversation continues).

Reporter follow-up ([jiz4oh, 2026-03-20](https://github.com/leepokai/Codync/issues/508#issuecomment-6995907908)) on the same machine (host 2.49.1, macOS, OpenCode **mise 2.3.2** via `opencode acp` → `serve --stdio`, not the registry build):

- After a **model change**, `session/new` and the next turns worked (3 turns with MCP).
- **Zero** `codync-host mcp` children **between** turns is expected; five appear during a turn.
- Loss hit **~1h44 later** on the **same** session id with **no** host session reopen — not the model-respawn path.
- Hypothesis: an in-process OpenCode config reload rebuilds MCP from `opencode.json` and drops ACP-injected Codync servers (file-config MCP may stay).

This PR does **not** prove OpenCode 2.3.2 reattaches bridges on `session/load`; it makes the host resend `mcpServers` when Codync can.

1. When connectors, computer control, team management or bot memory layout changes, the host bumps `mcp_layout_revision`, restarts the agent process when needed, and reopens with `session/load` and an updated `mcpServers` list — the saved conversation id stays.
2. For **OpenCode** backends, skip the in-memory “session already loaded” fast path so **every turn** calls `session/load` with `mcpServers` again (covers long idle on a live session where layout did not change).
3. Debug log: MCP server count on each session open request (`RUST_LOG=codync_host=debug`).

Documented in `docs/upstream-agents/opencode.md` as a patch until upstream reattaches reliably.

## Validation

- [x] Ran the change end to end on a real host plus every client it touches (not only builds and unit tests), headless where the tool allows — N/A: host-only; `mcp_session_e2e` covers layout reload via `session/load` and opencode per-turn reload
- [x] Ran CI's checks for the parts touched (host: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`; desktop: `npm run typecheck && npm test`; Android: the Gradle checks; iOS: the Kit tests) — local `mcp_session_e2e`; CI `codync-host` workflow on latest commit
- [x] UI change: the same change lands in iOS, Android, desktop and the terminal UI (or says which client is unaffected and why), with screenshots — N/A: host only
- [x] iPhone or Android change: lands in both apps and was checked on the iOS Simulator and the Android emulator — N/A
- [x] Platform code, packaging or the desktop main process: tested on macOS, Linux and Windows (say which ran) — Windows host e2e only
- [x] New feature: PostHog events added, docs (`docs/`, `web/content/docs/`) updated — upstream agent doc row added
- [x] Made with Claude Code: ran the `after-change` workflow (`.claude/workflows/after-change.js`) from the change's worktree and pasted its final report below — N/A: Cursor contributor session
- [x] Targets `dev`, not `main`

### Notes

- Verification still needs OpenCode **2.3.2** on macOS with a **multi-hour** idle on one session (reporter window was ~1h44; shorter idle may miss the loss).
- OpenCode per-turn `session/load` adds a small setup cost. Version bump left to maintainer per release policy.

Refs #508 (mitigation; keep open until verified on OpenCode + macOS)

## What's New: iPhone

### zh-Hant


### en-US


## What's New: Android

### zh-Hant


### en-US