## Overview
- The REST service starts automatically whenever you run the main process (e.g., `cargo run` with no subcommands). It shares the same lifecycle as the block scanner, so shutting down the binary also stops the API.
- By default the server binds to `127.0.0.1:8083`. Override it with `--api-listen <host:port>` or by setting `BRC721_API_LISTEN`. Bind only to trusted interfaces unless you have a reverse proxy or firewall in front of it.
- The API is implemented with [Axum](https://docs.rs/axum) and currently exposes read-only endpoints for node health, sync progress, and registered collections.

## Authentication
- There is no built-in authentication yet. The `BRC721_API_TOKEN` environment variable is reserved for a future release but is not enforced in the current build.
- Until token support lands, restrict access by:
  - Binding to `127.0.0.1` (default) and tunneling through SSH, Tailscale, or a reverse proxy.
  - Placing the service behind an HTTPS gateway that enforces its own authentication layer.
  - Avoiding public exposure of the port entirely.

## Endpoints

### `GET /health`
- Returns a plain status payload so you can wire the service into probes.
- Response `200 OK`:
  ```json
  {
    "status": "ok",
    "uptime_secs": 42
  }
  ```
  `uptime_secs` counts seconds since the REST process started.

### `GET /state`
- Reports the latest block the scanner persisted. If no blocks have been processed yet, `last` is `null`.
- Response `200 OK`:
  ```json
  {
    "last": {
      "height": 923580,
      "hash": "0000000000000000000example"
    }
  }
  ```

### `GET /collections`
- Lists every known collection. There is no pagination yet; the endpoint returns the full list sorted by insertion order.
- Response `200 OK`:
  ```json
  {
    "collections": [
      {
        "id": "850123:0",
        "evmCollectionAddress": "0x1234abcd00000000000000000000000000000000",
        "rebaseable": true
      }
    ]
  }
  ```
  The `id` format is `<height>:<txIndex>`, matching the scanner’s internal key.

### `GET /endpoints`
- Returns a machine-readable catalog of every public route exposed by the service, including method, path, and a short description.
- Response `200 OK`:
  ```json
  {
    "endpoints": [
      { "method": "GET", "path": "/health", "description": "Liveness probe with uptime counter" },
      { "method": "GET", "path": "/state", "description": "Latest processed Bitcoin block" }
    ]
  }
  ```
- Use this endpoint when debugging HTTP 404 responses or to build automated documentation.

### `GET /collections/{id}`
- Fetches a single collection by its `<height>:<txIndex>` identifier.
- Responses:
  - `200 OK` with the same body shape as entries in `/collections`.
  - `400 Bad Request` if the ID cannot be parsed (wrong delimiter, non-numeric height, etc.).
  - `404 Not Found` if the ID is well-formed but unknown.
  - `500 Internal Server Error` if the underlying storage layer (SQLite) fails.

### `GET /collections/{collection_id}/tokens/{token_id}`
- Returns the current ownership status for a specific token that belongs to a registered Bitcoin collection.
- `collection_id` follows the `<height>:<txIndex>` format, identical to the IDs returned by `/collections`.
- `token_id` must be a 256-bit TokenID expressed as a base‑10 string. The service derives the initial owner by reading the last 160 bits (`owner_h160`) of the identifier.
- Responses:
  - `200 OK` with the ownership payload shown below.
  - `400 Bad Request` if the collection ID or token ID is malformed.
  - `404 Not Found` when the collection does not exist in storage.
  - `500 Internal Server Error` if storage lookups fail.
- `owner_h160` is always present because ownership, even for registered tokens, is expressed as an H160 script hash.
- Example response for the **initial-owner** case (the only case currently implemented):
  ```json
  {
    "collection_id": "850123:0",
    "token_id": "1043755606923009056510026266671580063926660113753943375567",
    "ownership_status": "INITIAL_OWNER",
    "owner_h160": "0x00112233445566778899aabbccddeeff00112233"
  }
  ```
- The endpoint currently implements the **initial owner** branch only (Case B in the ownership spec). Active ownership detection backed by the UTXOL set will be added in a later iteration.

## Error Responses
- Non-existent or malformed resources return the status codes listed above. Unknown endpoints return `404` with:
  ```json
  {
    "error": "not_found",
    "hint": "See GET /endpoints for available routes"
  }
  ```
  Check your logs for more context—the server logs validation errors at `warn` and storage failures at `error`.
- When you receive a `500`, retry with exponential backoff. The storage call may have raced with a reset or compaction, and simply waiting a second before the next request usually suffices.

## Versioning & Stability
- The REST API is still experimental. Expect occasional breaking changes in field names or payload structure until the project declares a stable release.
- Breaking changes will be noted in the release notes and in this document. Pin your automation to a specific binary version if you require stability.

## Usage Examples
```bash
# Health probe
curl -s http://127.0.0.1:8083/health | jq

# Check scanner progress
curl -s http://127.0.0.1:8083/state

# List every collection
curl -s http://127.0.0.1:8083/collections | jq '.collections | length'

# Fetch a specific collection by height:txIndex
curl -s http://127.0.0.1:8083/collections/850123:0

# List available endpoints
curl -s http://127.0.0.1:8083/endpoints | jq
```
