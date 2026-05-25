# Testing And Benchmarks

The test strategy follows the architecture boundaries. Each module should have
direct unit tests, platform tests where OS behavior matters, integration tests
for full flows, and benchmarks for hot paths.

## Unit Tests

Core memory:

- Arena reset.
- Arena alignment.
- Arena out-of-memory.
- Slab allocation/free/reuse.
- Slab exhaustion.
- Ring buffer wraparound.
- Ring buffer full/empty states.

Error system:

- Error stack capacity.
- Context push order.
- File and line capture.
- Platform error capture.
- No-allocation failure paths.
- Worker error summary copying.

CLI:

- Flag parsing.
- Invalid flags.
- Ambiguous commands.
- Mode overrides.
- ASCII-only output formatting.
- Configured normal output sinks.
- Configured log sinks.
- Unsafe stdout mixing rejection.

TUI:

- ANSI input decoder.
- Partial escape sequences.
- Escape key timeout.
- Screen diff no-op.
- Screen diff changed runs.
- Theme token coverage.

Network:

- HTTP status parse.
- HTTP header slicing across fragmented buffers.
- Header limits.
- Content-Length body framing.
- TLS Memory BIO partial records.
- WANT_READ/WANT_WRITE routing.
- Network worker transaction ownership.
- Per-host and global transaction caps.
- Network backpressure pauses only affected transaction.
- Loader receives exactly one final network result.

Parsing:

- HTML lexer tokens.
- Suspend/resume behavior.
- Bound violations.
- Malformed input policy.

Storage:

- Cache envelope TTL validation.
- Cache hit/miss/stale.
- Default 4 hour TTL.
- Stale marker and data collection timestamp.
- CAS SHA-256 naming.
- Duplicate detection.
- Path normalization.
- Atomic write protocol.

Telemetry:

- Queue full policy.
- Redaction.
- POSIX/syslog level ordering.
- Multiple sink fanout.
- Log rotation.
- Optional anonymous usage statistics disabled by default.
- Trace formatting.
- Flush timeout.

Event loop and loaders:

- CLI tick drains bounded events.
- TUI tick drains bounded events.
- Wakeup interrupts wait.
- Cancellation has priority over progress.
- Progress events coalesce without dropping final results.
- Loader phase transitions are valid.
- Stale loader output includes stale marker and `collected_at`.
- Output sink failure interrupts CLI command execution.

## Platform Tests

Linux:

- Raw terminal restore.
- TTY detection.
- `io_uring` operation submit/complete.
- `mmap` abstraction.
- Atomic rename.
- Symlink creation.

Windows:

- VT mode enable/restore.
- TTY detection.
- IOCP operation submit/complete.
- `MapViewOfFile` abstraction.
- Atomic replace.
- Hardlink creation.
- Symlink fallback behavior.

Platform tests must be isolated and skip with clear reasons when a capability is
unavailable.

## Integration Tests

Required flows:

- Headless mode runs under redirected stdout.
- TUI mode initializes only on terminal stdout.
- CLI output contains no ANSI escapes.
- TLS Memory BIO handles partial records in a real transaction harness.
- Cache miss fetches and writes envelope.
- Cache hit avoids network.
- Stale cache fetches when policy allows.
- Cache-only stale returns a cache error.
- CAS duplicate flow stores one blob and creates multiple profile references.
- TUI command dispatch starts worker job and receives progress events.
- Cancellation cleans up outstanding work.
- Headless CLI command remains cancellable during slow network response.
- TUI input remains responsive during slow network response.
- Loader shows stale cache while background refresh continues in TUI mode.
- CLI refresh waits for required loader completion before output.
- Per-host network cap prevents one request group from starving another.

## Fault Injection

Faults to inject:

- Allocation budget exhausted.
- Slab exhausted.
- Ring buffer full.
- Short writes.
- Interrupted system calls.
- Network timeout.
- Slow network response.
- Worker event queue full.
- Loader final-result queue full.
- TLS handshake failure.
- Malformed HTTP.
- Corrupt cache envelope.
- CAS hash mismatch.
- Atomic rename failure.
- Terminal raw mode failure.

Fault tests should assert both result codes and cleanup behavior.

## Benchmarks

Benchmarks:

- HTML lexer cycles per byte.
- HTTP header parser cycles per byte.
- Ring buffer throughput.
- SHA-256 chunk size comparisons.
- TUI diff generation cost by screen size.
- Cache envelope parse time.
- CAS duplicate detection overhead.
- TLS decrypted byte throughput in harness.
- Network worker event throughput under bounded queues.
- CLI event-loop tick latency while network is saturated.
- TUI event-loop tick latency while network is saturated.
- Loader progress coalescing overhead.

Benchmark outputs should include:

- Platform.
- Compiler.
- Build mode.
- Input size.
- Iteration count.
- Median.
- Tail latency where relevant.

Responsiveness benchmarks should report p50, p95, and p99 tick latency. A
saturated network pool must not cause unbounded CLI/TUI tick latency growth.

## Test Naming

Test names should describe behavior, not implementation accidents.

Good:

- `ringbuffer_wraparound_preserves_order`
- `http_headers_fragmented_across_buffers`
- `cli_redirected_stdout_uses_headless_mode`

Bad:

- `test1`
- `parser_works`
- `foo_error`
