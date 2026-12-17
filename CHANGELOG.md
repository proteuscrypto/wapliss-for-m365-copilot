# Changelog

## Unreleased (2026-12-16)

- Repository moved to the [wapliss](https://github.com/wapliss) organization. The MCP Registry entry is now published as `io.github.wapliss/wapliss`; the old `io.github.proteuscrypto/wapliss` entry is deprecated.

## 1.1.0 (2026-12-16)

- MCP Registry entry: points to the central repository (https://github.com/proteuscrypto/wapliss), clearer title and description (hosted, no install; Claude, ChatGPT, Gemini), website https://wapliss.com.

## 1.0.0 — 2026-11-11

- First release: Microsoft 365 Copilot declarative agent (v1.9) with a remote MCP server action (plugin manifest v2.4, `RemoteMCPServer`) pointing to `https://wapliss.com/mcp/v1`.
- OAuth 2.1 with dynamic client registration through Agents Toolkit (`dcr/register`, `m365agents.yml` v1.13).
- Dynamic tool discovery (16 tools), agent instructions with safe reading and sending rules, 6 conversation starters.
- `scripts/validate.py` with the official Microsoft schemas (manifest v1.30, declarative agent v1.9, plugin v2.4).
