# Architecture Overview

`yavtop` is planned as a strict C99 LMS client with two equal interfaces: a
scriptable CLI and a raw ANSI TUI. The architecture favors small translation
units, explicit ownership, bounded memory, OS-backed async I/O, and stable
cross-module public headers.

The binary is one program with two boot modes. It is not a TUI application with
a CLI bolted on, and it is not a CLI application that sometimes emits cursor
control. Mode selection happens during bootstrap before terminal raw mode,
screen buffers, or interactive input are initialized.

## Primary Goals

- Build in strict C99.
- Build with xmake.
- Support Linux and MinGW Windows first.
- Depend on OpenSSL only for third-party functionality.
- Avoid ncurses, libcurl, readline, and external TUI frameworks.
- Keep public C identifiers under the `yav_` prefix.
- Keep module interfaces explicit and small.
- Keep allocation ownership visible at API boundaries.
- Keep hot paths free of mutexes where single-producer/single-consumer ownership
  is possible.
- Keep foreground CLI/TUI event loops responsive while network, parsing,
  storage, and telemetry work runs in bounded workers.
- Keep storage isolated by profile.

## Design Priorities

The project uses this priority order:

1. Safety.
2. Performance.
3. Developer experience.

Safety comes first because this client will handle credentials, session state,
downloaded files, cache metadata, terminal state, and network input from systems
outside the process. Performance comes second because the client should remain
responsive while parsing, downloading, hashing, caching, and rendering.
Developer experience comes third because the project should be maintainable in
plain C without hiding critical ownership behind frameworks.

## Target Source Layout

```text
.
|-- xmake.lua
|-- include/
|   |-- core/
|   |-- cli/
|   |-- tui/
|   |-- net/
|   |-- parse/
|   |-- storage/
|   |-- platform/
|   `-- telemetry/
|-- src/
|   |-- main.c
|   |-- core/
|   |-- cli/
|   |-- tui/
|   |-- net/
|   |-- parse/
|   |-- storage/
|   |-- platform/
|   |   |-- linux/
|   |   `-- windows/
|   `-- telemetry/
|-- tests/
|-- bench/
`-- docs/
```

`include/` exposes stable APIs only. It must not contain private helper
interfaces simply because two `.c` files want to share them. Private helpers
remain in `src/` as `static` functions or private headers scoped to an
implementation directory.

## Boot Sequence

`src/main.c` owns process bootstrap:

1. Initialize the crash-safe error stack.
2. Initialize telemetry with a minimal fallback sink.
3. Initialize platform detection and OS capability flags.
4. Initialize memory domains from fixed startup budgets.
5. Initialize OpenSSL.
6. Parse CLI flags into a process config object.
7. Load the active profile config.
8. Detect whether standard output is a terminal.
9. Dispatch to headless CLI when output is not a terminal or when flags force it.
10. Dispatch to raw ANSI TUI when output is a terminal and interactive mode is
    allowed.
11. Run cleanup in reverse ownership order.

No module below `main.c` should independently decide to enter raw terminal mode.
Only the bootstrap path may make that choice.

## Public Identifier Rule

All public C identifiers use `yav_` or `YAV_`:

- Functions: `yav_arena_reset`, `yav_http_parse_headers`.
- Types: `yav_result`, `yav_error_code`, `yav_tui_engine`.
- Macros: `YAV_TRY`, `YAV_FAIL`, `YAV_ERRNO`.
- Constants: `YAV_RING_CAPACITY_MAX`.

Private file-local identifiers may use shorter names when scoped with `static`,
but public headers must never export generic names such as `arena`, `error`,
`http_request`, or `logger`.

## Module Ownership

Each subsystem receives a dedicated `.c/.h` pair. A module should own one
concept, one state type, and one public API surface. If a module starts to own
multiple lifetimes or multiple external effects, split it.

The intended module list is:

- `core/error`
- `core/event`
- `core/thread`
- `core/worker_pool`
- `core/memory/arena`
- `core/memory/slab`
- `core/memory/ringbuffer`
- `cli/flags`
- `cli/headless`
- `config/schema`
- `config/load`
- `feature/flags`
- `feature/policy`
- `output/format`
- `output/sink`
- `output/router`
- `tui/engine`
- `tui/input`
- `tui/theme`
- `net/socket`
- `net/tls`
- `net/http`
- `net/coordinator`
- `parse/html`
- `storage/profile/user`
- `storage/profile/config`
- `storage/cache/envelope`
- `storage/cache/store`
- `storage/cas/hash`
- `storage/cas/dedupe`
- `storage/fs_utils`
- `platform/async`
- `platform/term`
- `platform/fs`
- `telemetry/logger`
- `telemetry/otel`
- `telemetry/trace`

`core/event` owns foreground event-loop primitives. `core/worker_pool` owns
fixed-size worker pool mechanics. `net/coordinator` owns HTTP transaction
scheduling and network concurrency limits.

## Dependency Direction

Dependencies flow inward:

- `main` may call every subsystem.
- `cli` and `tui` may call core, config, output, storage, network, parse, and
  telemetry.
- `output` may call core, platform filesystem, and telemetry only for reporting
  sink failures.
- `config` may call core, storage path helpers, parse helpers, and telemetry for
  validation diagnostics.
- `feature` may call core, config, storage cache, network when server-side
  policy is enabled, and telemetry for redacted diagnostics.
- `net` may call core, platform, and telemetry.
- `storage` may call core, platform, OpenSSL wrappers, and telemetry.
- `parse` may call core memory and error APIs.
- `platform` may call core error APIs but must not call TUI, CLI, net, storage,
  parse, or telemetry formatting.
- `core` must not depend on application modules.

This direction keeps the platform layer reusable and prevents terminal or
network details from leaking into storage and parsing code.

## Implementation Constraints

- Use fixed-width integer types through project typedefs.
- Avoid recursion.
- Put upper bounds on loops, queues, buffers, and retries.
- Prefer in-place initialization through output pointers for large structures.
- Pass structures larger than 16 bytes by pointer.
- Use arenas for temporary lifetimes and slabs for fixed object pools.
- Use SPSC queues for known single-producer/single-consumer handoffs.
- Use mutexes only outside hot paths and only with documented ownership.
- Use bounded foreground event-loop ticks for CLI and TUI mode.
- Keep network work off the foreground loop; submit requests through the
  network coordinator and receive results through loader events.
- Model user-visible long-running work as loaders so cache, network, parser,
  and storage phases can be cancelled, timed out, and rendered consistently.
- Handle every operating error with `yav_result` and an error stack push.
- Use assertions for programmer errors, invariants, and impossible states.

## OpenSSL Role

OpenSSL is used for:

- TLS.
- SHA-256.
- Profile encryption at rest.
- Secure random bytes where required.

The initial design does not require overriding OpenSSL allocators globally.
Allocator replacement can be considered later after allocation ownership is
measured and the integration risk is understood.

## Current Repository Status

The current repository contains a small C `hello world` binary and a basic
`xmake.lua`. These docs intentionally describe the target architecture rather
than the current implementation.
