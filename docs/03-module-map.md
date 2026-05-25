# Module Map

This document defines the target modules, their public headers, implementation
files, ownership, and dependency rules.

Every subsystem should have a dedicated `.c/.h` pair unless it is purely private
inside another subsystem. Public headers live under `include/`. Implementations
live under `src/`.

## Main

Files:

- `src/main.c`

Responsibilities:

- Process bootstrap.
- Platform detection.
- Error stack initialization.
- Telemetry bootstrap.
- Memory-domain initialization.
- OpenSSL initialization and cleanup.
- CLI flag parsing.
- Profile config loading.
- CLI/TUI dispatch.
- Reverse-order teardown.

`main.c` owns process lifetime. It should be boring, explicit, and ordered.

## Core

Files:

- `include/core/error.h`
- `src/core/error.c`
- `include/core/event.h`
- `src/core/event.c`
- `include/core/thread.h`
- `src/core/thread.c`
- `include/core/worker_pool.h`
- `src/core/worker_pool.c`
- `include/core/memory/arena.h`
- `src/core/memory/arena.c`
- `include/core/memory/slab.h`
- `src/core/memory/slab.c`
- `include/core/memory/ringbuffer.h`
- `src/core/memory/ringbuffer.c`

Responsibilities:

- Error reporting.
- Event abstraction.
- Foreground event-loop tick and wakeup integration.
- Thread lifecycle.
- Fixed-size worker pool lifecycle.
- Fixed lifetime memory.
- Fixed object pools.
- Bounded SPSC queues.
- Shared primitive types and invariants.

Core must not know about LMS concepts, terminal UI, HTTP semantics, storage
profiles, or telemetry formats.

## CLI

Files:

- `include/cli/flags.h`
- `src/cli/flags.c`
- `include/cli/headless.h`
- `src/cli/headless.c`
- `include/cli/loader.h`
- `src/cli/loader.c`

Responsibilities:

- Parse arguments.
- Validate command shape.
- Build process config.
- Route headless commands.
- Run bounded headless event-loop ticks.
- Advance CLI command loaders.
- Produce ASCII-only pipeline output.
- Map failures to stable exit codes.

The CLI parser is the source of truth for user-facing command options. Other
modules receive parsed config and should not parse `argv` themselves.

## Config

Files:

- `include/config/schema.h`
- `src/config/schema.c`
- `include/config/load.h`
- `src/config/load.c`

Responsibilities:

- Define the user config schema.
- Load global, profile, and command-specific config.
- Validate config values.
- Merge config with CLI overrides.
- Provide immutable runtime config to other modules.
- Report unknown or incompatible config keys.

Config is not a global variable. Bootstrap loads and validates it, then passes a
read-only runtime config through process context.

## Output

Files:

- `include/output/format.h`
- `src/output/format.c`
- `include/output/sink.h`
- `src/output/sink.c`
- `include/output/router.h`
- `src/output/router.c`

Responsibilities:

- Format normal command records as plain text, JSON, or other approved formats.
- Route normal command output to configured sinks.
- Keep normal output separate from logs and traces.
- Enforce ASCII/no-color policy for automation.
- Support explicit tee behavior when configured.
- Detect unsafe sink conflicts such as logs and records mixed on the same stream
  without explicit consent.

The output module is intentionally separate from telemetry. Normal command data
and diagnostic logs have different contracts.

## Feature Flags

Files:

- `include/feature/flags.h`
- `src/feature/flags.c`
- `include/feature/policy.h`
- `src/feature/policy.c`

Responsibilities:

- Evaluate local feature flags.
- Evaluate safety checks enabled or disabled by config.
- Apply server-side allow/block policy when enabled.
- Cache server-side policy with TTL.
- Define offline behavior for policy checks.
- Keep feature decisions auditable through logs.

Feature flags must not become scattered `if` statements across the codebase.
Subsystems should receive explicit capability decisions from process context or
small feature-specific config structs.

## TUI

Files:

- `include/tui/engine.h`
- `src/tui/engine.c`
- `include/tui/input.h`
- `src/tui/input.c`
- `include/tui/theme.h`
- `src/tui/theme.c`
- `include/tui/loader_view.h`
- `src/tui/loader_view.c`

Responsibilities:

- Raw ANSI rendering.
- Front/back buffer ownership.
- Minimal diff generation.
- Keyboard escape-sequence decoding.
- Theme token mapping.
- TUI event loop.
- Loader presentation state.
- Interaction state.

The TUI must not perform blocking network or disk work on the render thread.

## Network

Files:

- `include/net/socket.h`
- `src/net/socket.c`
- `include/net/tls.h`
- `src/net/tls.c`
- `include/net/http.h`
- `src/net/http.c`
- `include/net/coordinator.h`
- `src/net/coordinator.c`

Responsibilities:

- Non-blocking socket connect/read/write operations.
- TLS state machine with OpenSSL `SSL *` and Memory BIOs.
- HTTP request formatting.
- HTTP response status/header/body slicing.
- Network worker assignment and transaction caps.
- Loader-facing network progress and final-result events.
- Fragmented buffer handling.
- Explicit ownership of transient network buffers.

The network layer must not depend on libcurl. It owns the protocol machinery
needed by the application.

## Parsing

Files:

- `include/parse/html.h`
- `src/parse/html.c`

Responsibilities:

- HTML tokenization.
- Suspend/resume across fragmented inputs.
- Attribute and text extraction.
- Parser state validation.
- LMS-neutral token events.

The parser should not know where bytes came from and should not perform I/O.

## Storage

Files:

- `include/storage/profile/user.h`
- `src/storage/profile/user.c`
- `include/storage/profile/config.h`
- `src/storage/profile/config.c`
- `include/storage/cache/envelope.h`
- `src/storage/cache/envelope.c`
- `include/storage/cache/store.h`
- `src/storage/cache/store.c`
- `include/storage/cas/hash.h`
- `src/storage/cas/hash.c`
- `include/storage/cas/dedupe.h`
- `src/storage/cas/dedupe.c`
- `include/storage/fs_utils.h`
- `src/storage/fs_utils.c`

Responsibilities:

- Profile identity and directory layout.
- Human-readable profile config.
- Encrypted session state separation.
- Text cache metadata envelopes.
- Cache hit/miss/stale policy.
- SHA-256 streaming hashes.
- CAS duplicate detection.
- Symlink/hardlink reference creation.
- Normalized path construction.

Storage must isolate mutable profile state. Shared immutable CAS blobs are
allowed, but profile sessions and cache metadata must not be shared mutably.

## Platform

Files:

- `include/platform/async.h`
- `src/platform/linux/async.c`
- `src/platform/windows/async.c`
- `include/platform/term.h`
- `src/platform/linux/term.c`
- `src/platform/windows/term.c`
- `include/platform/fs.h`
- `src/platform/linux/fs.c`
- `src/platform/windows/fs.c`

Responsibilities:

- Terminal raw mode.
- Terminal size.
- ANSI/VT support.
- Restore-on-crash hooks.
- Async proactor API.
- Linux `io_uring` backend.
- Windows IOCP backend.
- Memory mapping.
- Atomic rename.
- Directory creation.
- Symlink and hardlink operations.
- UTF-16 and POSIX path conversions.

Platform code should contain OS conditionals so the rest of the project does
not accumulate `#ifdef` soup.

## Telemetry

Files:

- `include/telemetry/logger.h`
- `src/telemetry/logger.c`
- `include/telemetry/sink.h`
- `src/telemetry/sink.c`
- `include/telemetry/otel.h`
- `src/telemetry/otel.c`
- `include/telemetry/trace.h`
- `src/telemetry/trace.c`

Responsibilities:

- Bounded async log queue.
- POSIX/syslog-style log levels.
- Multiple diagnostic log sinks.
- Trace event recording.
- OTEL export formatting if enabled.
- Privacy filtering.
- Flush on shutdown.

Telemetry must not allocate on emergency error paths and must not mix diagnostic
logs with normal CLI records by default. Explicit config may route logs to
`stdout` only when sink conflict rules allow it.
