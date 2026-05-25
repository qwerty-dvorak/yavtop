# C99 CLI/TUI LMS Client Architecture Docs

This folder is the architectural source of truth for the planned C99 rewrite of
`yavtop`. The current repository is still a minimal C starter project, so the
documents describe the target structure, boundaries, rules, and test strategy
before implementation begins.

The application has two first-class boot modes:

- `cli`: non-interactive, pipeable, ASCII-only output for scripts, terminals,
  files, and tools such as `grep`, `awk`, and CI jobs.
- `tui`: interactive raw ANSI terminal UI for humans using a real terminal.

The mode boundary is strict. TUI output must never leak into pipeline output.
Headless CLI output must not rely on terminal cursor movement, color, raw mode,
alternate screen buffers, or interactive prompts.

The CLI path is designed as a UNIX tool. It reads explicit inputs, writes
ordinary command output to configured output sinks, writes diagnostics to
configured log sinks, uses stable exit codes, and must be safe to run from cron
without a terminal.

## Documents

- [01-architecture-overview.md](01-architecture-overview.md): goals,
  constraints, boot sequence, source tree, ownership model, and design rules.
- [02-boot-modes.md](02-boot-modes.md): CLI/TUI detection, dispatch,
  output contracts, and process lifecycle.
- [03-module-map.md](03-module-map.md): public headers, implementation files,
  module responsibilities, and dependency direction.
- [04-error-system.md](04-error-system.md): `yav_result`, error codes,
  thread-local error stacks, and no-allocation failure reporting.
- [05-memory.md](05-memory.md): arenas, slabs, ring buffers, startup allocation,
  and C99 ownership rules.
- [06-platform.md](06-platform.md): terminal, async, filesystem, Linux
  `io_uring`, Windows IOCP, and path normalization.
- [07-network.md](07-network.md): socket, TLS, HTTP, worker-pool threading,
  fragmentation, ownership, and OpenSSL integration.
- [08-cli.md](08-cli.md): flag parsing, headless event loop, loader behavior,
  ASCII output, and script stability.
- [09-tui.md](09-tui.md): raw ANSI renderer, screen buffers, input decoding,
  loader presentation, themes, and event ownership.
- [10-storage.md](10-storage.md): profiles, config, encrypted session state,
  cache envelopes, CAS, symlinks, hardlinks, and isolation.
- [11-parsing.md](11-parsing.md): HTML lexer/parser boundaries, suspend/resume,
  and LMS adapter placement.
- [12-telemetry.md](12-telemetry.md): logging, traces, OTEL formatting,
  privacy, and async flushing.
- [13-concurrency.md](13-concurrency.md): thread ownership, worker pools,
  event loops, loaders, queues, atomics, backpressure, and event flow.
- [14-security.md](14-security.md): credentials, encryption at rest, TLS,
  filesystem hardening, and sensitive memory handling.
- [15-testing-benchmarks.md](15-testing-benchmarks.md): unit, platform,
  integration, benchmark, and fault-injection coverage.
- [16-style-rules.md](16-style-rules.md): C99 project rules derived from
  TigerBeetle's `TIGER_STYLE.md`.
- [17-public-api-contracts.md](17-public-api-contracts.md): expected public API
  shapes, ownership annotations, and cross-module call rules.
- [18-build-portability.md](18-build-portability.md): xmake, C99, Linux,
  MinGW Windows, warnings, and dependency policy.
- [19-lms-adapter-boundary.md](19-lms-adapter-boundary.md): where concrete LMS
  auth, endpoint, and domain mapping should live once chosen.
- [20-risks-open-decisions.md](20-risks-open-decisions.md): likely issues,
  bottlenecks, pitfalls, incompatibilities, and decisions still needing owner
  input.
- [21-config-output-logging.md](21-config-output-logging.md): user config,
  output sinks, log sinks, POSIX-style levels, colors, HTTP timeouts, and
  routing rules.
- [22-unix-cron-integration.md](22-unix-cron-integration.md): UNIX philosophy,
  cron behavior, default non-interactive operation, lock files, and automation
  contracts.
- [23-feature-flags-usage-sharing.md](23-feature-flags-usage-sharing.md):
  feature flags, server-side allow/block controls, and optional anonymous usage
  statistics.

## Non-Goals For The First Implementation

- No concrete LMS endpoint model until a target LMS and auth flow are selected.
- No ncurses, libcurl, readline, terminal framework, or external TUI framework.
- No global OpenSSL allocator override as an initial hard requirement.
- No generic plugin system or scripting runtime.
- No macOS support in the initial platform matrix.

## Core Vocabulary

- `Profile`: isolated user/profile identity and its mutable state.
- `Session`: encrypted authentication state for one profile.
- `CAS`: content-addressable store for immutable binary blobs named by SHA-256.
- `Envelope`: metadata wrapper around text cache entries.
- `Request arena`: temporary memory valid for one command or HTTP request.
- `View arena`: temporary memory valid for one TUI view state refresh.
- `Render arena`: temporary memory valid for one render frame.
- `Control plane`: command dispatch, metadata, state transitions, and UI events.
- `Data plane`: bytes from sockets, TLS records, HTTP bodies, files, and hashes.
- `Loader`: user-visible state machine for work that may involve cache,
  network, parsing, and storage stages.
- `Foreground loop`: CLI or TUI event loop that owns command state and responds
  to input, cancellation, worker events, and timeouts.
