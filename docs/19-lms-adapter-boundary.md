# LMS Adapter Boundary

The LMS-specific API surface is intentionally abstract until a concrete LMS
target, authentication flow, and endpoint model are selected. This document
defines where that future work should live so core modules do not absorb LMS
assumptions too early.

## Why The Boundary Exists

Different LMS products expose different combinations of:

- HTML pages.
- JSON APIs.
- Redirect-based login.
- CSRF tokens.
- Session cookies.
- Download URLs.
- Course IDs.
- Grade schemas.
- Assignment states.

The core client should provide networking, parsing, storage, CLI/TUI, and
security primitives. It should not hard-code one LMS into those primitives.

## Future Adapter Responsibilities

A future LMS adapter should own:

- Login flow.
- Endpoint paths.
- Redirect interpretation.
- CSRF extraction.
- Cookie/session interpretation.
- Course list extraction.
- Assignment extraction.
- Grade extraction.
- File list extraction.
- Download request construction.
- LMS-specific error mapping.

The adapter may use:

- `net/http` for requests and responses.
- `parse/html` for HTML token streams.
- Future JSON parser if needed.
- `storage/cache` for page/API caches.
- `storage/cas` for downloaded immutable files.
- `telemetry/trace` for operation timing.

## What The Adapter Must Not Own

The adapter must not own:

- Terminal raw mode.
- CLI output formatting policy.
- CAS hash implementation.
- TLS certificate verification policy.
- Profile encryption primitives.
- Platform path conversion.
- Generic HTTP parser internals.
- Generic HTML lexer internals.

This prevents the first LMS integration from distorting reusable infrastructure.

## Domain Records

The adapter should emit normalized records such as:

- Course.
- Assignment.
- Grade.
- Announcement.
- File.
- Submission.

Records should use stable IDs and explicit source metadata:

- Source URL.
- Profile ID.
- Fetch timestamp.
- Cache validation state.
- Parser/adapter version.

## CLI And TUI Consumption

CLI should format adapter records into ASCII text or JSON.

TUI should convert adapter records into view models. View models belong to the
TUI layer, not the adapter. This keeps the adapter usable in headless mode.

## Cache Keys

Cache keys should include:

- Profile ID.
- LMS base URL.
- Endpoint or page URL.
- Auth-sensitive partition key if required.
- Adapter version where parsed output is cached.

Raw cache content and parsed cache output may have different invalidation rules.

## Auth Flow Placement

Authentication should be split:

- Adapter: knows which pages/endpoints and fields are needed.
- Network: performs HTTP/TLS.
- Storage: persists encrypted session state.
- Security module/design: defines encryption and redaction rules.
- CLI/TUI: obtains user intent and displays outcomes.

No layer should log credentials or session tokens.

## Test Fixtures

Once a target LMS is chosen, adapter tests should include:

- Login success fixture.
- Login failure fixture.
- CSRF token extraction fixture.
- Course list fixture.
- Grade page fixture.
- Assignment list fixture.
- File download fixture.
- Redirect loop fixture.
- Expired session fixture.
- Malformed HTML fixture.

Fixtures must be scrubbed of real credentials and tokens.

