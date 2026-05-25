# Error System

The error system separates operating errors from programmer errors.

Operating errors are expected failures such as network timeouts, invalid config,
permission errors, malformed HTTP responses, and cache misses. They are returned
as `yav_result` and recorded in a fixed-capacity thread-local error stack.

Programmer errors are invalid invariants, impossible states, bad API usage, and
memory ownership violations. They are asserted and should crash during testing
or abort predictably in production.

## Public Types

The public API should expose:

```text
yav_result
yav_error_code
yav_error_frame
yav_error_stack
```

`yav_result` is for ordinary success/failure. It should be simple enough to
check at every call site.

`yav_error_code` is stable and categorical. It is not a place for every possible
message. Examples:

- `YAV_ERROR_OK`
- `YAV_ERROR_INVALID_ARGUMENT`
- `YAV_ERROR_OUT_OF_MEMORY`
- `YAV_ERROR_SYSTEM`
- `YAV_ERROR_NETWORK`
- `YAV_ERROR_TLS`
- `YAV_ERROR_HTTP`
- `YAV_ERROR_PARSE`
- `YAV_ERROR_STORAGE`
- `YAV_ERROR_AUTH`
- `YAV_ERROR_TERMINAL`
- `YAV_ERROR_INTERNAL`

## Error Frame

Each error frame stores:

- Stable error code.
- Source file.
- Source line.
- Platform error value: `errno` on POSIX, `GetLastError()` on Windows.
- Short context text.

The context text is fixed capacity. Pushing an error must not allocate. If text
does not fit, it is truncated in a documented way and marked as truncated.

## Thread-Local Stack

Each thread owns a fixed-capacity error stack.

Rules:

- Initialize before any subsystem can fail.
- Pushing must not allocate.
- Pushing must be async-signal-safe only for the emergency subset documented by
  the platform layer.
- Preserve push order.
- Do not share one thread's stack across another thread.
- When worker failure is reported to the UI thread, copy a bounded summary into
  an event payload.

Capacity is fixed. When full, the stack should retain enough information to
diagnose the root cause. A recommended policy is to keep the oldest frame and
the newest frames while recording that overflow occurred.

## Macros

The intended macros are:

- `YAV_TRY(expr)`: evaluate an expression returning `yav_result`, propagate on
  failure, and preserve stack context.
- `YAV_FAIL(code, text)`: push a file/line-aware frame and return failure.
- `YAV_ERRNO(code, text)`: capture `errno` or platform equivalent, push, and
  return failure.
- `YAV_ASSERT(expr)`: assert programmer invariants.

Macros exist to attach file and line consistently. They must not hide control
flow so much that call sites become unclear.

## Ownership Rules

The error stack does not own heap memory.

Error contexts should be short and local:

- Good: `"open profile config"`
- Good: `"parse cache envelope"`
- Bad: full HTTP body
- Bad: full filesystem path containing secrets
- Bad: user password or cookie value

Large diagnostics belong in telemetry with privacy filtering, not in the error
stack.

## Failure Boundaries

Every public function should document:

- What operating errors it can return.
- Whether it pushes an error frame on failure.
- Whether caller should add context.
- Whether output parameters are modified on failure.

For example, a parser may return `YAV_ERROR_PARSE` without knowing the command
that triggered it. The caller can add `"parse grades page"` context before
returning to CLI or TUI.

## CLI Rendering

Headless CLI error rendering must be deterministic:

- Top-level message on `stderr`.
- Optional stack frames when `--verbose` or debug mode is enabled.
- No color unless explicitly allowed by a future flag and `stderr` is a TTY.
- No ANSI escapes on `stdout`.

## TUI Rendering

The TUI should convert errors into structured events:

- User-facing summary.
- Retryability flag.
- Source subsystem.
- Optional detail panel.

The render thread should not directly inspect another thread's error stack.
Worker threads send bounded failure events.

## Tests

Required tests:

- Stack initializes without heap allocation.
- Push preserves code, file, line, platform error, and context.
- Capacity overflow is deterministic.
- `YAV_TRY` propagates failures.
- `YAV_FAIL` records file and line.
- `YAV_ERRNO` captures platform error before it can be clobbered.
- CLI formatting is ASCII-only.
- Worker error summaries do not reference freed memory.

