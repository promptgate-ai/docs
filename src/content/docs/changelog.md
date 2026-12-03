---
title: "Changelog"
description: "All notable changes to PromptGate are documented in this file."
---

<!-- Generated from CHANGELOG.md by scripts/sync-docs.mjs. Edit the source, not this file. -->

All notable changes to PromptGate are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.12.1] - 2026-12-03

Fewer tokens for agents with many tools, and OAuth connections that
survive two processes. With `mcp.tool_search`, agents list two tools —
find and call — instead of hundreds of definitions in every prompt,
and every check of a direct call still applies. The gateway and a CLI
command no longer renew one OAuth connection at the same time, which
made providers that rotate refresh tokens end it. On the request path
v0.12.1 measures like v0.12.0
(release run).

### Added

- Tool search: with `mcp.tool_search: on` (or `auto`, above 40 tools)
  agents list two tools instead of every tool —
  `promptgate__find_tools` finds the tools the key may use by name and
  description, `promptgate__call_tool` calls one through every check a
  direct call meets (allowlists, access levels, approvals, guardrails,
  limits). Ten servers of twenty tools: 27,961 bytes of definitions in
  every prompt become 813 ([tool search](/mcp/#tool-search)).

### Fixed

- OAuth: the gateway and a CLI command (`oauth refresh`, `apis call`,
  `mcp call`) could renew the same connection at once and use one
  refresh token twice — which providers that rotate refresh tokens
  treat as theft, revoking the connection. A renewal now takes a lease
  in the request log (schema v20); a process that finds one waits for
  the other's token, and a refused refresh token whose connection
  another process renewed meanwhile takes that token instead of asking
  for a reconnect. A renewed token that can't be stored is tried again
  ([tokens over time](/oauth/#tokens-over-time)).

## Earlier releases

- [0.12.x](/changelog/v0-12/) — agent permissions: read, write or full per MCP server, tool and API; approvals through MCP elicitation
- [0.11.x](/changelog/v0-11/) — injections hidden in what an agent reads: tag characters, indirect kinds, masks per role, `prompt_injection_contextual`; 0.11.1 PDF and Office files masked as text, HashJack
- [0.10.x](/changelog/v0-10/) — the Management API, OpenTelemetry, encrypted request content, the `commands` guard, `model check`
- [0.9.x](/changelog/v0-9/) — operations: audit chain, webhooks, first-run wizard, guardrail lists; 0.9.1–0.9.2 a shorter first start, pause and resume, Kimi
- [0.8.x](/changelog/v0-8/) — the API Gateway and OAuth connections; 0.8.1 Claude subscriptions through passthrough
- [0.7.x](/changelog/v0-7/) — the MCP gateway
- [0.6.x](/changelog/v0-6/)
- [0.5.x](/changelog/v0-5/)
- [0.4.x](/changelog/v0-4/)
- [0.3.x](/changelog/v0-3/)
- [0.2.x](/changelog/v0-2/)
- [0.1.x](/changelog/v0-1/)

[Unreleased]: https://github.com/promptgate-ai/promptgate/compare/v0.12.1...HEAD
[0.12.1]: https://github.com/promptgate-ai/promptgate/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/promptgate-ai/promptgate/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/promptgate-ai/promptgate/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/promptgate-ai/promptgate/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/promptgate-ai/promptgate/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/promptgate-ai/promptgate/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/promptgate-ai/promptgate/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/promptgate-ai/promptgate/compare/v0.8.1...v0.9.0
