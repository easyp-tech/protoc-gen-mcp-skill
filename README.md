# protoc-gen-mcp-skill

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

An agent skill that teaches AI coding assistants (Claude Code, Antigravity, Cursor, Codex, Copilot) how to design, generate, and wire proto-first **Model Context Protocol (MCP)** servers using [`protoc-gen-mcp` v1.2.0](https://github.com/easyp-tech/protoc-gen-mcp) and [EasyP v1](https://easyp.tech).

## Installation

Install globally using the [skills.sh](https://skills.sh) CLI:

```bash
npx skills add easyp-tech/protoc-gen-mcp-skill -g
```

Or install locally inside a single project:

```bash
npx skills add easyp-tech/protoc-gen-mcp-skill
```

## What This Skill Covers

- **All 6 Target Languages (+ JS):** Go, Python (`dataclass`, `protobuf`, `dataclass+protobuf`), Java, Kotlin, TypeScript (and compiled JavaScript), and **Swift 6.2+**.
- **Full MCP Primitive Surface (`mcp.options.v1`):** Tools (including multimodal `ImageContent` / `AudioContent` via `FieldOptions.content`), Prompts (`prompt`), Resources (`resource`: static `uri`, RFC 6570 `uri_template`, raw `content_field`, `source_file`), file-scoped Server Factories (`server` with `title`, `instructions`, `instructions_file`), Stateless Streamable HTTP with OAuth 2.1 / RS256 JWKS and per-tool `required_scopes`, and MCP Apps UI (`app_ui`, `ui://`, CSP).
- **EasyP v1 Toolchain:** Split config (`protobuf.mod`, `protobuf.lock`, `easyp.yaml`, `easyp.gen.yaml`) pinned to `protoc-gen-mcp v1.2.0` plus exact companion runtime installation commands.
- **ProtoJSON & JSON Schema Contract:** Proto3-driven requiredness, 17 supported Well-Known Types, nullability, and fail-fast rules.

## Structure

- `skills/protoc-gen-mcp/SKILL.md` — workflow, target matrix, runtime packages, and design rules
- `skills/protoc-gen-mcp/references/options-reference.md` — full `mcp.options.v1` (`91001`–`91010`) option reference
- `skills/protoc-gen-mcp/references/schema-mapping.md` — Proto3 → JSON Schema & ProtoJSON mapping
- `skills/protoc-gen-mcp/examples/` — runnable v1.2.0 examples for Go, Python (3 handler modes), Java, Kotlin, TypeScript, JavaScript, and Swift

## License

MIT License — see [LICENSE](LICENSE).
