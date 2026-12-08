# essayfolio

Read a published profile and essays, the meeting types offered, and live call availability. essayfolio is a local forwarding client for the hosted MCP service at janlinketscher.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_profile`** — Who Jan Linketscher is: managing director and shareholder of the digital agency i22 (Bonn), his background, how his texts are written, and how to contact him.
- **`list_essays`** — List the essays, newest first: title, date, one-sentence summary, topics, URL and slug.
- **`get_essay`** — Full text of one essay as Markdown (with front matter). Required: `slug`.
- **`search`** — Full-text search across all essays and pages (about, context). Required: `query`.
- **`list_meeting_types`** — The kinds of calls that can be booked with Jan Linketscher ("kennenlernen" (Kennenlernen, 30 min), "sparring" (Sparring, 60 min)), with duration, purpose and a booking link for humans.
- **`get_availability`** — Free time slots for a call with Jan Linketscher. Required: `meeting_type`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/essayfolio mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "essayfolio": {
      "command": "npx",
      "args": ["-y", "@reneturcios/essayfolio", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/essayfolio
docker run --rm ghcr.io/cloudcorprecords/essayfolio get_profile '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
essayfolio get_profile '{}'
essayfolio list_essays '{}'
essayfolio --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://janlinketscher.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so essayfolio sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `essayfolio error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 6 tools.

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
