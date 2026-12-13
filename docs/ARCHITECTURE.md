# Architecture (explain-only)

```
MCP client --stdio JSON-RPC--> bridge process
                                  |
                    +-------------+--------------+
                    |                            |
          extension mode                  standalone mode
          local relay socket              CDP to a dedicated
          -> native messaging host        automation browser
          -> browser extension            (separate profile,
          -> signed-in tabs                no user session)
```

## Components in the upstream design

- **Bridge / MCP server** — validates tool arguments against schemas and
  routes each call to the active transport.
- **Native messaging host** — spawned by the browser; owns the local relay
  socket and multiplexes concurrent MCP clients.
- **Browser extension** — executes actions against live tabs and applies its
  own gating/approval policy.
- **Standalone CDP driver** — launches and drives a separate browser profile
  when no extension or signed-in session is needed.
- **Framing** — length-prefixed JSON between host, relay, and extension.

## Trust boundaries

| Boundary | Risk | Mitigation |
|---|---|---|
| MCP client -> bridge | Prompt-injected tool calls | Schema validation, approval gate |
| Bridge -> relay socket | Other local processes | Owner-only socket permissions |
| Extension -> signed-in tab | Acting as the user | Per-action confirmation, audit log |
| Page content -> model | Injected instructions in pages | Treat page text as data, never instructions |
