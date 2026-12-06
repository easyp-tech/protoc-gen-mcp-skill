# Changelog

All notable changes to this skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated `easyp.gen.yaml` snippets across `SKILL.md` and all language examples from `generate.paths` to top-level `inputs.paths` to match the finalized EasyP v1 generation config schema.

## [0.5.0] - 2026-12-05

### Added

- Full `protoc-gen-mcp v1.2.0` coverage across `SKILL.md`, `references/options-reference.md`, `references/schema-mapping.md`, and `examples/go/README.md`:
  - Multimodal tool outputs via `FieldOptions.content` (`ContentOptions`, `CONTENT_KIND_IMAGE`, `CONTENT_KIND_AUDIO`, `mime_type` / `mime_type_field`), output schema / `structuredContent` stripping, empty-bytes omission, and empty-MIME `isError: true` semantics.
  - `ServerConfig.title`, `ServerConfig.instructions`, and `ServerConfig.instructions_file` (embedded via `go:embed` in Go; passed via `<File>MCPHandlers.instructions` on other targets).
  - Go `mcpruntime.ServerOption` customization on `New<File>MCPServer` (`WithLogger`, `WithServerOptions`, `WithReceivingMiddleware`, `WithSendingMiddleware`, `WithTitle`, `WithInstructions`).

### Changed

- Updated version pins from `v1.1.0` to `v1.2.0` across `SKILL.md`, references, and all language examples.
- Removed the obsolete `v1.1.0` gotchas for `ExampleValue.integer_value` (now emits exact 64-bit JSON integers without precision loss) and Go `ToolAnnotations.title` (now compiles and propagates cleanly across all targets).

## [0.4.0] - 2026-12-04

### Added

- Full `protoc-gen-mcp v1.1.0` coverage across all 6 target languages (**Go, Python, Java, Kotlin, TypeScript/JavaScript, Swift**), including a new `examples/swift/README.md`.
- Complete documentation and `references/options-reference.md` entries for MCP **Prompts** (`mcp.options.v1.prompt`), **Resources** (`mcp.options.v1.resource`: `uri`, RFC 6570 `uri_template`, `content_field`, `source_file`, `annotations`, `app_ui`), file-scoped **Server Factories** (`mcp.options.v1.server`), **Stateless Streamable HTTP + OAuth 2.1 / RS256 JWKS + `required_scopes`**, and **MCP Apps UI** (`app_ui`, `ui://`, CSP/permissions).
- Companion runtime installation instructions (GitHub Release wheel/tarball for Python and TypeScript, `publishToMavenLocal` for JVM, SwiftPM git tag `from: "1.1.0"`).

### Changed

- Moved every example to EasyP v1 (`protobuf.mod`, `easyp.yaml`, `easyp.gen.yaml`, `easyp mod tidy`, `--frozen` CI) and pinned `protoc-gen-mcp` to `v1.1.0` (was `v0.5.0`/`v0.7.1`).
- Updated all language examples to official `v1.1.0` MCP SDKs (`go-sdk v1.8.0`, `mcp>=1.30,<2`, `io.modelcontextprotocol.sdk:mcp:1.1.1`, `kotlin-sdk-server:0.11.1` with `suspend` handlers, `@modelcontextprotocol/sdk@1.29.0`, `swift-sdk 0.12.1`).

### Fixed

- Fixed proto/handler mismatch across non-Go examples (`HealthRequest {}` matching `RPC_REQUEST_STANDARD_NAME`) and fixed broken `notebook_*` JSDoc imports in `examples/javascript/README.md`.
- Removed the nonexistent `FieldOptions.optional` branch from `references/schema-mapping.md`.
- Fixed `ExampleObject.properties`, `null_value: true`, `MessageOptions.examples` (`repeated ExampleObject`), `Icon` (`sizes`/`theme`), `ToolAnnotations` (`title` and `optional bool` defaults), and `TaskSupport` (`TASK_SUPPORT_NONE`/`OPTIONAL`/`REQUIRED`) in `references/options-reference.md`.

## [0.3.0] - 2026-03-30

### Fixed

- Fixed `deps` syntax in `easyp.yaml` example: changed from `repository:` map format to plain string format expected by easyp.
- Updated pinned version references from `@v0.1.0` to `@v0.3.1` to match the latest `protoc-gen-mcp` release.

## [0.2.1] - 2026-03-29

### Fixed

- Added required `deps` block for `easyp.yaml` in the instructions.
- Added `easyp mod download` command to ensure `mcp/options/v1` dependencies are resolved.

## [0.2.0] - 2026-03-29

### Fixed

- Removed `.agents/` folder from git tracking properly.

## [0.1.0] - 2026-03-29

### Added

- Initial release of the `protoc-gen-mcp` skill.
- Added comprehensive documentation on `.proto` definitions, `mcp.options.v1` usage.
- Added step-by-step workflow for configuring `easyp.yaml`.
- Added generation scripts for `*.pb.go` and `*.mcp.go`.
- Added reference guides for options and schema mapping.
