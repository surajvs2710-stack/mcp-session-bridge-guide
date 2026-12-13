# MCP Session Bridge — Integration Notes

By **Suraj Singh**. Explain-only notes about a third-party project. This
repository contains **no upstream source code** and is not affiliated with,
endorsed by, or published by the upstream authors.

## Upstream project

- Project: MCP Session Bridge by T3raTech Solutions (Pvt) Ltd
- Upstream: https://github.com/t3ratech/mcp-session-bridge
- Upstream licence: Apache-2.0 (see the upstream `LICENSE` and `NOTICE`;
  trademarks and the companion browser extension are not covered by that grant)

Install and use the bridge from upstream. These notes only explain the
architecture pattern and the safety checks to apply when an MCP server can
act inside an authenticated browser session.

## What the pattern is

An MCP client talks JSON-RPC over stdio to a local bridge process. The bridge
either (a) forwards tool calls through a local native-messaging host to a
browser extension running in the user's own signed-in profile, or
(b) drives a separate, dedicated automation browser over CDP. Mode (a) can
reach pages that require the user's login; mode (b) cannot, and that
isolation is often the safer default.

## Safety rules for any such bridge

1. **Never export session material.** Cookies, tokens, and storage state stay
   in the browser profile; tool results should be page content, not credentials.
2. **Local transport only.** Relay sockets should be owner-only (filesystem
   permissions / loopback) and reject other local users.
3. **Approval gate for irreversible actions.** Submitting forms, sending
   messages, purchases, and deletions need explicit human confirmation.
4. **Least privilege per tool.** Read-only tools by default; write tools
   separately enabled.
5. **Audit log.** Record tool name, target origin, and outcome — never secrets.
6. **Prefer the isolated browser** when a task does not need a real login.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the component breakdown
and [docs/CHECKLIST.md](docs/CHECKLIST.md) for a pre-flight checklist.

## Licence

These notes are MIT-licensed (see [LICENSE](LICENSE)). The upstream project
remains under its own Apache-2.0 licence and trademarks.
