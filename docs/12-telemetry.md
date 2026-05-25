# Telemetry Architecture

Telemetry covers system logs, traces, counters, and optional OTEL export
formatting. It must be useful in development and operations without polluting
normal CLI records or leaking sensitive data.

## Telemetry Modules

Files:

- `include/telemetry/logger.h`
- `src/telemetry/logger.c`
- `include/telemetry/sink.h`
- `src/telemetry/sink.c`
- `include/telemetry/otel.h`
- `src/telemetry/otel.c`
- `include/telemetry/trace.h`
- `src/telemetry/trace.c`

## Logger

The logger owns:

- Log level filtering.
- Bounded log event queue.
- Sink routing.
- Multiple sink fanout.
- Emergency fallback sink.
- Flush on shutdown.

Rules:

- Never mix logs with normal CLI records by default.
- Allow logs to route to `stdout`, `stderr`, file, append-only file, or null only
  through explicit config.
- Reject unsafe routing when normal output and logs both target `stdout` unless
  an explicit mixed-stream option is enabled.
- Avoid allocation in log event creation.
- Truncate long messages deterministically.
- Redact sensitive fields.
- Include subsystem, level, and short context.
- Preserve enough ordering to diagnose worker failures.

## Log Levels

System log levels follow the POSIX/syslog severity model:

- `emerg`: system is unusable.
- `alert`: action must be taken immediately.
- `crit`: critical condition.
- `err`: error condition.
- `warning`: warning condition.
- `notice`: normal but significant condition.
- `info`: informational message.
- `debug`: debug-level message.

The project may expose aliases such as `error` for user familiarity, but the
internal level order should remain compatible with the syslog model.

## Log Sinks

Supported sink types:

- `stderr`.
- `stdout`.
- `file`.
- `append_file`.
- `null`.
- `platform_log` later, such as syslog or Windows Event Log.

Multiple sinks are allowed. Each sink has:

- Minimum level.
- Format.
- Path or stream.
- Redaction policy.
- Flush policy.
- Rotation policy if file rotation is implemented.
- Whether it is allowed in CLI, TUI, or both.

Sink fanout must be bounded. A slow file sink must not block TUI rendering
indefinitely. CLI shutdown may wait for configured flush within a timeout.

File log rotation is in scope for the first version. Rotation policy belongs to
the sink config so each file sink can choose size, count, and retention behavior
independently.

## Tracing

Trace events are structured timing records:

- Operation ID.
- Parent operation ID.
- Subsystem.
- Start timestamp.
- End timestamp or duration.
- Result code.
- Optional bounded attributes.

Trace events are useful for:

- Network request timing.
- TLS handshake timing.
- Cache hit/miss/stale timing.
- CAS hashing timing.
- TUI frame timing.
- Parser bytes per second.

## OTEL

The OTEL module should format telemetry for export only when configured. It is
not required for core operation.

Rules:

- Keep OTEL formatting out of hot paths.
- Use bounded queues.
- Drop or sample telemetry under pressure according to documented policy.
- Never block UI rendering on telemetry export.
- Never block CLI output completion on remote telemetry export.

## Privacy

Sensitive data must not be logged:

- Passwords.
- Cookies.
- Tokens.
- Session file plaintext.
- Full URLs containing sensitive query parameters.
- Response bodies unless explicitly redacted and opted in for debugging.

The logger should support structured fields that can be marked sensitive so
formatters redact them consistently.

Anonymous usage statistics are opt-in only. The default is disabled. If enabled,
usage telemetry must be separate from local logs, redacted, documented, and
routable through the same bounded telemetry architecture.

## CLI Behavior

Headless CLI:

- `stdout` is reserved for command output by default.
- `stderr` may receive errors and warnings by default.
- User config may route normal output and logs elsewhere.
- Logs may go to `stdout` only when explicitly configured and safe for the
  selected output routing.
- Verbose diagnostics require a verbosity flag.
- Machine-readable output must not contain logs.

## TUI Behavior

TUI:

- May show user-facing errors in the interface.
- May write logs to file.
- Must avoid writing raw logs into the alternate screen unless there is an
  explicit diagnostics panel.
- Must flush logs before restoring terminal only when that does not risk
  blocking shutdown indefinitely.

## Tests

Required tests:

- Logger queue full policy.
- Log truncation.
- Sensitive field redaction.
- POSIX/syslog level ordering.
- Multiple sink fanout.
- CLI mode does not write logs to stdout by default.
- Unsafe stdout log/record mixing is rejected by default.
- Trace event parent/child relationships.
- OTEL formatter handles bounded attributes.
- Telemetry flush timeout.
- Emergency fallback sink avoids heap allocation.
