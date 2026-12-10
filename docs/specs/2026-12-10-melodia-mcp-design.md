# MelodiaAPI MCP Server Design (`@melodiabl/mcp`)

**Date:** 2026-12-10  
**Branch:** `vankho` (based on `upstream/dev`)  
**Status:** Approved design — ready for spec review

---

## 1. Purpose and Scope

Expose MelodiaAPI's versioned HTTP API (`/v1/*`) to AI agents via the Model Context Protocol (MCP) as an isolated Node.js package (`packages/mcp`) that consumes the central API over HTTP through `@melodiabl/sdk` (`packages/sdk`).

### Goals
- Provide a clean, lightweight MCP surface (~16 tools + 2 read-only resources) that gives agents ergonomic access to high-frequency capabilities while preserving dynamic discovery and invocation of any eligible operation in `/v1/api/catalog`.
- Decouple the MCP server core (`createMelodiaMcpServer`) from the transport so `stdio` ships first and `StreamableHTTPServerTransport` can be attached later without rewriting tools, resources, or policies.
- Enforce safe defaults for AI agents: no API key leakage, no payments/admin/NSFW operations, bounded inline binary responses, opt-in sandboxed local file I/O, and structured actionable errors.

### Explicit Non-Goals (YAGNI)
- No direct imports of server internals (`src/lib/*`, `src/settings.json`, PostgreSQL, or Redis) inside `packages/mcp`.
- No Streamable HTTP server endpoint in v1 (core stays transport-agnostic so it can be mounted in a follow-up).
- No automatic billing, subscription management, API key lifecycle, or admin panel tools.
- No publishing to the public npm registry as part of this design.

---

## 2. Architecture and Module Layout

```text
packages/mcp/
├── package.json            # @melodiabl/mcp, ESM ("type": "module"), bin: melodia-mcp, engines: node >=22.12.0
├── README.md               # Setup guide for Claude Desktop, Cursor, Antigravity, env vars, and guardrails
├── bin/
│   └── stdio.js            # CLI entry point: loads config, instantiates MelodiaClient & server, connects StdioServerTransport
├── src/
│   ├── config.js           # Env parsing and strict validation (URL scheme, timeouts, limits, allow/deny lists)
│   ├── policy.js           # Hard deny rules, optional allow/deny overrides, secret-param stripping, availability gate
│   ├── catalogCache.js     # TTL cache over GET /v1/api/catalog (0 credits), filtering, and lookup by operationId
│   ├── binaryHandler.js    # Handles ArrayBuffer responses (MCP image block <= 1 MiB or optional safe file save) & safe file reads
│   ├── errorMapper.js      # Converts MelodiaError / validation / transport errors into redacted MCP isError payloads
│   ├── server.js           # createMelodiaMcpServer({ client, policy, catalogCache, binaryHandler }) — transport-agnostic
│   └── tools/
│       ├── discovery.js    # melodia_api_status, melodia_list_operations, melodia_describe_operation, melodia_call_operation
│       ├── curated.js      # 9 curated first-class tools mapped to MelodiaClient methods
│       └── jobs.js         # melodia_create_job, melodia_get_job, melodia_wait_job
└── test/
    ├── config.test.js
    ├── policy.test.js
    ├── discovery.test.js
    ├── curated-binary.test.js
    └── jobs-errors.test.js
```

### Dependencies
- `packages/mcp/package.json` declares:
  - `@modelcontextprotocol/sdk` (official MCP SDK for `McpServer`, `StdioServerTransport`, and `InMemoryTransport` in tests)
  - `zod` (aligned with root project schema validation and `@modelcontextprotocol/sdk` tool input schemas)
  - `@melodiabl/sdk` (`file:../sdk` local workspace reference)
- No new runtime dependencies are added to the root `package.json` of the Express API server.

### Backward-Compatible Prerequisite in `packages/sdk`
- In `packages/sdk/index.js`, `MelodiaClient.request()` currently returns `{ success: true, data: ArrayBuffer, meta: { requestId, creditsUsed } }` for non-JSON binary responses without preserving the HTTP `Content-Type` header.
- Extend binary `meta` to include `contentType: response.headers.get('content-type')?.split(';')[0].trim().toLowerCase() || 'application/octet-stream'` and update `packages/sdk/index.d.ts` accordingly.
- Also allow `MelodiaClient` to omit the `Authorization` header when `apiKey` is empty/undefined so local/free discovery endpoints work cleanly when `API_AUTH_MODE=off` without sending `Bearer undefined`.

---

## 3. Configuration (`src/config.js`)

| Environment Variable | Default | Validation / Constraints |
| --- | --- | --- |
| `MELODIA_API_URL` | `https://api.melodiaauris.qzz.io` | Valid URL; must use `https:`. Plain `http:` is permitted only for `localhost`, `127.0.0.1`, or `[::1]`. Credentials in URL are rejected. |
| `MELODIA_API_KEY` | `""` (optional at boot) | Trimmed string; never logged or included in MCP outputs. Required by central API when auth is enabled. |
| `MELODIA_MCP_TIMEOUT_MS` | `30000` | Integer `1000..120000` passed as `MelodiaClient` timeout. |
| `MELODIA_MCP_CATALOG_TTL_MS` | `300000` | Integer `5000..3600000` (5 min default) for `/v1/api/catalog` cache. |
| `MELODIA_MCP_MAX_INLINE_BYTES` | `1048576` | Integer `65536..4194304` (1 MiB default) cap for inline MCP `image` base64 blocks. |
| `MELODIA_MCP_ALLOWED_DIR` | unset | Optional absolute directory path. When unset, all local disk reads (multipart uploads) and writes (saving large binaries) are disabled. |
| `MELODIA_MCP_ALLOW_OPERATIONS` | unset | Optional comma-separated list of permitted `operationId` or `scope` names (acts as an allow-list on top of hard denies). |
| `MELODIA_MCP_DENY_OPERATIONS` | unset | Optional comma-separated list of extra blocked `operationId` or `scope` names. |

### `stdio` Stream Discipline
- `stdout` is strictly reserved for JSON-RPC MCP frames.
- All diagnostic logs write only to `stderr` and redact `Authorization`, `apikey`, `api_key`, `x-api-key`, and `media_token`.

---

## 4. MCP Surface (16 Tools + 2 Resources)

### 4.1 Discovery & Central Invocation Meta-Tools (`src/tools/discovery.js`)

| Tool Name | Underlying Endpoint | Credits | Annotations | Purpose & Parameters |
| --- | --- | --- | --- | --- |
| `melodia_api_status` | `GET /v1/api/status` | 0 | `readOnlyHint: true` | Returns server status, runtime capabilities, and load snapshot. |
| `melodia_list_operations` | `GET /v1/api/catalog` (cached) | 0 | `readOnlyHint: true` | Lists policy-approved configured operations. Optional filters: `category`, `product`, `query`, `refresh` (`boolean`). Returns compact summaries (`operationId`, `name`, `productId`, `method`, `versionedPath`, `credits`, `requiredParams`). |
| `melodia_describe_operation` | `GET /v1/api/catalog` (cached) | 0 | `readOnlyHint: true` | Input: `{ operationId }`. Returns full OpenAPI descriptor (`parameters`, `requestBody`, `responseTypes`, `credits`, `responseExample`) if allowed by policy. |
| `melodia_call_operation` | Catalog-resolved `/v1/*` | Per op | `readOnlyHint: false`, `destructiveHint: false` | Input: `{ operationId, query?, body?, filePath?, saveToFile?, idempotencyKey? }`. Resolves `method` and `versionedPath` exclusively from the cached catalog (never accepts raw URLs/paths), validates policy & availability, strips secret params, executes via `MelodiaClient.request()`, and formats JSON or binary outputs. |

### 4.2 Curated First-Class Tools (`src/tools/curated.js`)

Each curated tool validates arguments with `zod`, enforces policy (including availability checks where appropriate), and invokes the corresponding `MelodiaClient` method or `/v1/*` path:

| Tool Name | Underlying Route(s) | Annotations | Inputs |
| --- | --- | --- | --- |
| `melodia_search_youtube` | `GET /v1/search/youtube` | `readOnlyHint: true` | `{ query }` |
| `melodia_search_music` | `GET /v1/search/itunes-songs`, `itunes-albums`, `itunes-artists`, `itunes-lookup`, or `local-tracks` | `readOnlyHint: true` | `{ query, kind: 'songs' \| 'albums' \| 'artists' \| 'local_tracks' \| 'lookup', country?, limit? }` |
| `melodia_search_lyrics` | `GET /v1/search/lyrics-catalog` or `GET /v1/search/lyrics-synced` | `readOnlyHint: true` | `{ query?, id?, limit? }` (mutually exclusive: `id` fetches synced lyrics, `query` searches catalog) |
| `melodia_search_anime` | `GET /v1/anime/animedao/search` or `GET /v1/anime/manga` | `readOnlyHint: true` | `{ query, kind: 'anime' \| 'manga' }` |
| `melodia_search_pokemon` | `GET /v1/search/pokemon` | `readOnlyHint: true` | `{ query }` |
| `melodia_search_gifs` | `GET /v1/search/tenor` or `GET /v1/anime/reaction` | `readOnlyHint: true` | `{ mode: 'tenor' \| 'reaction', queryOrType }` |
| `melodia_translate` | `POST /v1/tools/translate` or `POST /v1/tools/detect-language` | `readOnlyHint: true` | `{ text, target?, source? }` (if `target` is omitted, calls detect-language) |
| `melodia_generate_qr` | `GET /v1/tools/txt2qr` (via `client.request` to retain binary `meta`) | `readOnlyHint: true` | `{ text, saveToFile?: boolean }` → returns inline MCP `image/png` block |
| `melodia_generate_brat` | `GET /v1/imagecreator/brat` (via `client.request` to retain binary `meta`) | `readOnlyHint: true` | `{ text, saveToFile?: boolean }` → returns inline MCP `image/png` block |

### 4.3 Async Jobs Tools (`src/tools/jobs.js`)

| Tool Name | Underlying Route | Annotations | Inputs & Behavior |
| --- | --- | --- | --- |
| `melodia_create_job` | `POST /v1/jobs` | `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false` | `{ kind, input, idempotencyKey? }`. Enqueues heavy async work (OCR, screenshot, TTS, audio) and returns job ID & initial state. |
| `melodia_get_job` | `GET /v1/jobs/:id` | `readOnlyHint: true` | `{ id }`. Returns current job status, result metadata, and temporary signed `fileUrl` when completed. |
| `melodia_wait_job` | `GET /v1/jobs/:id` (poll) | `readOnlyHint: true` | `{ id, timeoutMs?, intervalMs? }` (`timeoutMs` default `60000`, max `300000`; `intervalMs` default `1000`, min `500`). Propagates MCP request `AbortSignal` and returns completed job with signed `fileUrl`. |

### 4.4 Read-Only MCP Resources (`src/server.js`)

| Resource URI | Source | MIME Type | Description |
| --- | --- | --- | --- |
| `melodia://catalog` | `catalogCache.get()` | `application/json` | Policy-filtered catalog of enabled operations, product groups, and credit weights (0 credits). |
| `melodia://status` | `GET /v1/api/status` | `application/json` | Live server status and local capability snapshot (0 credits). |

---

## 5. Security Policy (`src/policy.js`)

1. **Hard-blocked scopes & path prefixes** (cannot be re-enabled via `MELODIA_MCP_ALLOW_OPERATIONS`):
   - Scopes: `orderkuota`, `billing`, `admin`, `me`, `developers`
   - Operation IDs: `random_nsfw`, `download_xnxx`, `download_xvideos`
2. **Safe-filtering parameters**:
   - Strips secret parameter keys (`apikey`, `api_key`, `api-key`, `x-api-key`, `media_token`) from any `query` or `body` before calling `MelodiaClient`.
   - For `search_booru`, strips/rejects `adult` truthy values so adult content remains blocked by default.
3. **Availability gate**:
   - Operations whose descriptor has `availability !== 'configured'` are excluded from `melodia_list_operations` / `melodia://catalog` and rejected locally in `melodia_call_operation` with code `OPERATION_UNAVAILABLE` before hitting the network.
4. **Optional narrow scoping**:
   - If `MELODIA_MCP_ALLOW_OPERATIONS` is set, an operation must match an entry by `operationId` or `scope` (and still pass hard denies).
   - If `MELODIA_MCP_DENY_OPERATIONS` is set, matching `operationId` or `scope` entries are blocked.
5. **No arbitrary path invocation**:
   - `melodia_call_operation` never constructs a URL from user-supplied paths; it looks up `operationId` in the cached catalog and uses only the catalog's `versionedPath` (which `MelodiaClient` also enforces starts with `/v1/` on the configured origin).

---

## 6. Binary Responses and Local File Handling (`src/binaryHandler.js`)

### Outbound Binary Responses (API → Agent)
- Supported inline image MIME types: `image/png`, `image/jpeg`, `image/webp`.
- If response MIME is a supported image and `byteLength <= maxInlineBytes` (default 1 MiB) and `saveToFile` is not requested:
  - Return two MCP content blocks:
    1. `{ type: 'image', data: Buffer.from(arrayBuffer).toString('base64'), mimeType }`
    2. `{ type: 'text', text: JSON.stringify({ mimeType, bytes, meta }) }`
- If `saveToFile` is requested OR response exceeds `maxInlineBytes` OR MIME is non-image (`audio/mpeg`, `audio/wav`, `application/pdf`, `application/octet-stream`):
  - If `MELODIA_MCP_ALLOWED_DIR` is configured:
    - Validate directory via `fs.realpath`, always generate a safe server-chosen unique filename (`melodia-<uuid>.<ext>` based on MIME type; callers pass boolean `saveToFile: true`, never arbitrary output paths), verify resolved target stays within `allowedDir`, write bytes with `flag: 'wx'`, and return `{ savedPath, mimeType, bytes, meta }`.
  - If `MELODIA_MCP_ALLOWED_DIR` is NOT configured:
    - Do not embed oversized base64 or write to disk. Return an actionable structured response `{ mimeType, bytes, meta, truncated: true, hint: 'Binary response exceeds inline limit or is non-image. Use /v1/jobs for temporary signed file URLs or configure MELODIA_MCP_ALLOWED_DIR to save files locally.' }`.

### Inbound File Uploads (Agent → API for `multipart/form-data` operations)
- Allowed only when `MELODIA_MCP_ALLOWED_DIR` is explicitly configured and the catalog descriptor specifies `multipart/form-data`.
- Resolve both `MELODIA_MCP_ALLOWED_DIR` and `filePath` via `fs.realpath`; verify `resolvedFile` starts with `resolvedAllowedDir + path.sep` (blocking symlink escapes and `..` traversal).
- Enforce `stat.size <= 8 * 1024 * 1024` (8 MiB, matching `MelodiaClient` limit), read into a `Blob`, and submit via `FormData`.
- When `MELODIA_MCP_ALLOWED_DIR` is unset, reject with `isError: true` and code `LOCAL_FILES_DISABLED`.

---

## 7. Error Handling (`src/errorMapper.js`)

All tool handlers wrap execution in a shared error mapper returning MCP `{ isError: true, content: [{ type: 'text', text: JSON.stringify(payload) }] }` with:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "status": 429,
    "message": "Too many requests",
    "reason": "EDGE_LIMIT",
    "hint": "Wait before retrying",
    "retryable": true,
    "retryAfterSeconds": 15,
    "param": null,
    "requestId": "uuid-if-available"
  }
}
```

- Maps `MelodiaError` fields directly.
- Maps local policy/config/validation errors to deterministic codes (`OPERATION_DENIED`, `OPERATION_NOT_FOUND`, `OPERATION_UNAVAILABLE`, `LOCAL_FILES_DISABLED`, `PATH_OUTSIDE_ALLOWED_DIR`, `FILE_TOO_LARGE`, `INVALID_INPUT`).
- Redacts any accidental occurrence of `MELODIA_API_KEY`, `Bearer <token>`, `apikey=...`, or `media_token=...` before serializing.
- Never leaks raw stack traces.

---

## 8. Testing and CI Verification

All tests run offline and deterministically with `node --test`, connecting a real `@modelcontextprotocol/sdk` `Client` to `createMelodiaMcpServer` over `InMemoryTransport` and injecting a mock `fetch` into `MelodiaClient`:

1. **`test/config.test.js`**: rejects remote plain `http://`, accepts `http://127.0.0.1` and `https://`, rejects URL credentials, clamps/validates numeric env bounds, handles unset `MELODIA_MCP_ALLOWED_DIR`.
2. **`test/policy.test.js`**: verifies hard deny of `orderkuota`/`billing`/`admin`/`me`/`developers`/`random_nsfw`/`download_xnxx`/`download_xvideos`, rejection of `unavailable` operations, secret param stripping, `booru` adult guard, and `ALLOW`/`DENY` overrides.
3. **`test/discovery.test.js`**: verifies `/v1/api/catalog` TTL caching & refresh, `melodia_list_operations` filters, `melodia_describe_operation`, `melodia_call_operation` safe resolution by `operationId`, and `melodia://catalog` + `melodia://status` resources.
4. **`test/curated-binary.test.js`**: verifies curated tools (`youtube`, `music`, `lyrics`, `anime`, `pokemon`, `gifs`, `translate`, `qr`, `brat`), inline MCP `image` blocks for PNG `<= maxInlineBytes`, safe metadata fallback when `> maxInlineBytes` without `allowedDir`, safe file write/read inside `allowedDir`, and rejection of path traversal / symlink escapes.
5. **`test/jobs-errors.test.js`**: verifies `create_job`, `get_job`, `wait_job` completion & `AbortSignal` cancellation, and `errorMapper` handling for `401`, `429`, `503`, and network errors with API key redaction.
6. **SDK regression test**: extend `test/sdk.test.js` in the root repo to verify `meta.contentType` on binary responses and omitted `Authorization` header when `apiKey` is unset.
7. **CI integration**: add `packages/mcp` install, `npm test`, and `npm audit --audit-level=moderate` to `.github/workflows/verify.yml` during implementation.
