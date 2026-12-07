# tileatlas

Search a published interior-materials catalogue by spec, material and finish; read stock status. tileatlas is a local forwarding client for the hosted MCP service at jitdot.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_materials`** — 짓닷(jitdot.com)에 공개된 인테리어 마감재(타일 · 마루 · 카펫타일 · LVT · 포보)를 조건으로 찾는다.
- **`get_materials`** — 짓닷코드(jitdot code)로 자재의 공개 정보를 본다 — 표시명 · 분류 · 재질 · 마감 · 규격(mm) · 사진 · 설계 파일 유무 · 재고 유무 · 공개 소비자가. Required: `codes`.
- **`get_design_files`** — 자재 하나의 설계 파일(스케치업 재질 .skm · 캐드 해치 .pat · 캐드 범례 .dxf · 텍스처 사진)이 있는지와 받는 곳을 본다. Required: `code`.
- **`check_stock`** — 짓닷코드로 지금 재고 상태를 본다. Required: `codes`.
- **`list_filters`** — 고를 수 있는 분류 · 규격 · 재질 · 마감과 그 종수를 본다.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/tileatlas mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "tileatlas": {
      "command": "npx",
      "args": ["-y", "@reneturcios/tileatlas", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/tileatlas
docker run --rm ghcr.io/cloudcorprecords/tileatlas search_materials '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
tileatlas search_materials '{}'
tileatlas get_materials '{"codes":["a","b"]}'
tileatlas --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://jitdot.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so tileatlas sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `tileatlas error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
