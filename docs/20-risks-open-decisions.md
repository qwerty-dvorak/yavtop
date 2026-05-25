# Risks And Open Decisions

This document records likely issues, bottlenecks, pitfalls, incompatibilities,
and decisions that still need owner input. It exists to keep architecture risk
visible before implementation begins.

## Async Backend Compatibility

Risk:

- Linux `io_uring` and Windows IOCP do not have identical semantics.
- Cancellation, file operations, socket readiness, timeout behavior, and buffer
  ownership can differ.

Pitfall:

- Designing the public async API too close to `io_uring` will make Windows hard.
- Designing it too generically can hide performance-critical details.

Decision needed:

- Should the public async API expose operation categories only, or should it
  expose backend capability flags so higher layers can adapt?

## CLI Output Versus Logs

Risk:

- Configurable output and log routing can accidentally mix machine-readable
  records with diagnostics on the same stream.

Pitfall:

- Allowing logs to `stdout` by default breaks pipelines and cron jobs.
- Forbidding logs to `stdout` entirely blocks legitimate scripted use where
  normal output is routed to a file.

Decision needed:

- Decided: mixed normal-output/log `stdout` routing is allowed only through an
  explicit user debugging option. It is never the default and must be rejected
  unless the config or CLI flag clearly opts into mixed output.

## Config Scope

Risk:

- User config can grow into a hidden global policy system.

Pitfall:

- Modules reading config directly become coupled and hard to test.

Decision needed:

- Should config be passed as one immutable `yav_runtime_config`, or should each
  subsystem receive a smaller extracted config struct?

## Cron Concurrency

Risk:

- A daily cron job can overlap with a previous slow run and corrupt cache or
  session state.

Pitfall:

- A global process lock is simple but blocks unrelated profiles.
- Per-profile locks are more flexible but require precise storage ownership.

Decision needed:

- Should lock policy be global, per profile, per command, or configurable?

Expanded explanation:

- `global` means any running `yavtop` command blocks every other command for
  every profile. This is safest but can make unrelated users/profiles wait.
- `profile` means only commands using the same profile block each other. This is
  a practical default for cron because session files and profile caches are the
  main mutable state.
- `command` means commands for the same profile may run concurrently unless they
  are the same command. This is more parallel but risks subtle cache/session
  races unless command write sets are very clear.
- `configurable` means the user can choose per profile or per cron job. This is
  flexible but requires careful validation so unsafe combinations are not
  silently accepted.

The implementation question is what should happen when `cron` starts
`yavtop grades` while a previous `yavtop sync` is still running for the same
profile. The choices are fail immediately, wait for a bounded time, skip with a
notice log, or allow both if their write sets do not overlap.

## Cache Invalidation

Risk:

- LMS pages may not provide reliable ETag or Last-Modified headers.

Pitfall:

- TTL-only caching can serve stale grades.
- Always-refresh behavior defeats cron efficiency and offline usage.

Decision needed:

- Decided: default cache TTL is 4 hours for all cacheable command categories
  until a concrete LMS target justifies command-specific defaults.
- Decided: stale cached data may be displayed only with a stale marker.
- Decided: every test and command output that depends on fetched/cacheable data
  should include or expose `collected_at` time so users can see when data was
  collected.

## Authentication Model

Risk:

- Different LMS auth flows require different state machines.

Pitfall:

- Hard-coding username/password form login can fail for SSO, OAuth, MFA, or
  institution-specific redirects.

Decision needed:

- Which LMS and auth flow is the first concrete target?
- Should the initial architecture support browser-assisted login, device flow,
  or only form login?

Current status:

- Deferred until the LMS target is chosen.

## Windows Filesystem Links

Risk:

- Hardlinks require same-volume storage.
- Symlinks may require Developer Mode or elevated privileges.

Pitfall:

- A CAS on one drive and profile directory on another can make hardlinks fail.

Decision needed:

- Decided: if Windows hardlink creation fails, copy the CAS blob into the
  profile reference location and log a warning. The copy fallback preserves
  correctness at the cost of deduplication.

## Color Policy

Risk:

- Custom CLI colors are useful for humans but dangerous for scripts.

Pitfall:

- Color defaults based only on TTY can still break configured file sinks.

Decision needed:

- Decided: CLI and TUI colors are both customizable and can be customized
  independently.
- Still open: should color be disabled for all configured file sinks even when
  another sink is a TTY?

## HTTP Timeout Defaults

Risk:

- Short timeouts fail on slow LMS systems.
- Long timeouts make cron jobs hang.

Pitfall:

- One timeout value is not enough for DNS, connect, TLS handshake, first byte,
  body read, and total command runtime.

Decision needed:

- Decided: cron/default total HTTP timeout budget is 30 seconds.
- Should retries use exponential backoff, fixed intervals, or no retry by
  default?

## Network Worker Starvation

Risk:

- A slow LMS host or large download can consume network workers and make the CLI
  appear hung or the TUI stop updating loader state.

Pitfall:

- Treating worker thread count as the only concurrency control hides socket,
  memory, per-host, and per-profile contention.
- Letting network workers push unbounded progress events can starve input,
  rendering, cancellation, or final-result delivery.

Decision needed:

- Decided: network worker pool size and HTTP in-flight transaction caps are
  separate configuration values.
- Decided: per-host, per-command, and per-profile caps are required.
- Decided: progress events may be coalesced, but final result, timeout, and
  cancellation events cannot be dropped.

## Event Loop Responsiveness

Risk:

- A headless CLI command can accidentally become a synchronous pipeline around
  network, parser, storage, and output operations.

Pitfall:

- Blocking inside one long request delays `SIGINT`, timeout handling, output
  sink failure detection, and cron lock expiry.
- TUI rendering can starve worker completions if event draining is unbounded, or
  worker draining can starve rendering if render invalidation is never reached.

Decision needed:

- Decided: CLI and TUI both run bounded foreground event-loop ticks.
- Decided: wakeup/event notification is required in the platform async API.
- Still open: final numeric defaults for event tick budgets after benchmarks on
  Linux and Windows.

## OpenSSL Ownership

Risk:

- OpenSSL has internal allocation and lifecycle rules that do not match project
  arenas.

Pitfall:

- Passing raw `SSL *` around creates cleanup ambiguity.

Decision needed:

- Should all OpenSSL objects be hidden behind module-private wrappers from day
  one?

## HTML Parsing Scope

Risk:

- HTML from LMS pages may be malformed, large, or script-generated.

Pitfall:

- A minimal lexer may be insufficient for real LMS pages.
- A full HTML5 parser conflicts with the no-dependency and bounded-complexity
  goals.

Decision needed:

- Is the first LMS target known to have server-rendered HTML that is practical
  for a small lexer?

## Operational Logging

Risk:

- Logs need to help cron debugging without leaking credentials.

Pitfall:

- File logs can grow without bound.
- Debug logs can accidentally include URLs with sensitive query strings.

Decision needed:

- Decided: log rotation is in scope for the first version.
- Decided: logs default to `stderr`, with file sinks configurable.

## Questions For The Project Owner

Please decide or clarify:

- What is the first target LMS and auth flow?
- What should happen when a cron job overlaps a previous run: fail, wait, skip,
  or allow non-overlapping commands?
- Should retries use exponential backoff, fixed intervals, or no retry by
  default?
- Are the initial network concurrency caps acceptable: global `8`, per-host
  `4`, per-command `4`, per-profile `4`?
- What p95/p99 CLI and TUI event-loop latency targets should benchmarks enforce?
- Should color be disabled for all configured file sinks?
- Should all OpenSSL objects be hidden behind module-private wrappers from day
  one?
- Is the first LMS target likely to have server-rendered HTML that a small lexer
  can parse?
- What anonymous usage statistics, if any, are acceptable to collect when the
  user opts in?
- Should feature flags be local-only at first, or should server-side allow/block
  checks be part of the first version?
