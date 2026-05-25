# Config, Output, And Logging

User config controls defaults for CLI behavior, output sinks, log sinks, color,
HTTP timeouts, cache policy, retries, and cron safety. CLI flags can override
config for one invocation.

The design separates three concepts:

- Normal command output: records the user asked for.
- Diagnostics/system logs: operational messages about what happened.
- Traces/metrics: structured timing and counters.

Mixing those by accident breaks UNIX composition.

Runtime config also controls bounded worker and event-loop behavior. These
limits are safety controls, not tuning trivia: they prevent slow network,
storage, or logging work from making CLI cancellation, TUI rendering, or output
flushes lag indefinitely.

## Config Layering

Recommended merge order:

1. Built-in safe defaults.
2. Global user config.
3. Profile config.
4. Command-specific config.
5. Environment overrides if adopted.
6. CLI flags.

Later layers override earlier layers. The resulting runtime config is immutable
and passed through process context.

Unknown config keys are not fatal by default. They must generate warning logs on
every run so typos and stale config are visible without breaking automation.

## Output Configuration

Normal output config controls command records.

Fields:

- `format`: `text`, `json`, or future approved formats.
- `sinks`: ordered list of normal output sinks.
- `default_sink`: usually `stdout`.
- `path`: optional configured output file path.
- `file_path`: when file sink is used.
- `file_mode`: `create`, `truncate`, `append`, or `fail_if_exists`.
- `ascii_only`: default true for CLI.
- `newline_final`: default true.
- `stable_order`: default true.
- `tee`: whether multiple normal output sinks are allowed.

Sink types:

- `stdout`.
- `stderr` only if explicitly configured for unusual workflows.
- `file`.
- `append_file`.
- `null`.

Normal output should not go to telemetry sinks.

Default normal output is `stdout`. User config or CLI flags may redirect it to a
file, append-only file, null sink, or tee configuration.

## Log Configuration

Log config controls diagnostics and system logs.

Levels follow POSIX/syslog severity order:

- `emerg`
- `alert`
- `crit`
- `err`
- `warning`
- `notice`
- `info`
- `debug`

Each log sink has:

- `type`: `stderr`, `stdout`, `file`, `append_file`, `null`, or future
  `platform_log`.
- `level_min`.
- `format`: `plain`, `logfmt`, `json`, or future approved formats.
- `path` for file sinks.
- `flush`: `line`, `batch`, `shutdown`, or `never`.
- `flush_timeout_ms`.
- `redact`: true by default.
- `rotation`: optional rotation policy for file sinks.
- `allow_cli`: true or false.
- `allow_tui`: true or false.

Multiple log sinks are allowed. For example, warnings and above can go to
`stderr`, while debug logs go to a file.

## Sink Conflict Rules

Default rules:

- Normal command output uses `stdout`.
- Logs use `stderr`.
- Traces go to file or null unless explicitly exported.
- Logs and normal records cannot share `stdout` by default.
- JSON command output cannot share a sink with plain logs.
- File sinks should fail if parent directories are missing unless config allows
  creation.

Optional explicit override:

- `allow_mixed_stdout`: permits logs and records on stdout for user debugging.

This override should be treated as dangerous because it breaks pipelines. It is
allowed only when explicitly configured or requested by CLI flag.

## Color Configuration

Color config:

- `enabled`: `auto`, `always`, or `never`.
- `no_color`: boolean hard override.
- `cli_palette`: CLI-specific semantic color map.
- `tui_palette`: TUI-specific semantic color map.

Semantic tokens:

- `normal`
- `muted`
- `header`
- `selected`
- `success`
- `warning`
- `error`
- `progress`

CLI color rules:

- Disabled when normal output sink is not a TTY.
- Disabled when `no_color` is true.
- Disabled for JSON.
- Disabled in cron-safe profiles unless explicitly forced.
- Never used for ASCII-only machine output.

TUI color rules:

- Uses semantic theme tokens.
- Requires ANSI/VT capability.
- Can be customized independently from CLI colors.

## HTTP Configuration

HTTP config should avoid one vague timeout.

Fields:

- `dns_timeout_ms`
- `connect_timeout_ms`
- `tls_timeout_ms`
- `request_header_timeout_ms`
- `first_byte_timeout_ms`
- `body_idle_timeout_ms`
- `total_timeout_ms`
- `retry_count`
- `retry_backoff_ms_initial`
- `retry_backoff_ms_max`
- `redirect_max`
- `body_size_bytes_max`
- `header_size_bytes_max`
- `user_agent`
- `tls_verify`
- `network_worker_count`
- `http_global_inflight_max`
- `http_per_host_inflight_max`
- `http_per_command_inflight_max`
- `http_per_profile_inflight_max`

Default `total_timeout_ms` is 30000. Cron profiles may override it, but they
should keep a bounded total timeout so jobs cannot hang indefinitely.

Worker count and in-flight request caps are separate. `network_worker_count`
limits local network worker threads. The `http_*_inflight_max` values limit
transactions, sockets, memory pressure, and LMS load.

Defaults should be conservative:

- `network_worker_count`: `min(4, max(1, cpu_count))`.
- `http_global_inflight_max`: `8`.
- `http_per_host_inflight_max`: `4`.
- `http_per_command_inflight_max`: `4`.
- `http_per_profile_inflight_max`: `4`.

Config validation must reject zero values unless a field explicitly allows
disabling network work for a command profile.

## Event Loop And Loader Configuration

Fields:

- `event_tick_events_max`
- `event_wait_ms_max`
- `loader_progress_coalesce_ms`
- `loader_shutdown_timeout_ms`
- `output_flush_timeout_ms`
- `log_flush_timeout_ms`

Recommended defaults:

- `event_tick_events_max`: `128`.
- `event_wait_ms_max`: `50` for TUI, `250` for CLI.
- `loader_progress_coalesce_ms`: `100`.
- `loader_shutdown_timeout_ms`: `5000`.
- `output_flush_timeout_ms`: `5000`.
- `log_flush_timeout_ms`: `2000`.

The TUI wait default is shorter because input and rendering need low latency.
The CLI can wait longer because it does not repaint, but cancellation and
timeouts must still wake the loop immediately.

Loader progress coalescing applies only to progress. Final success, failure,
timeout, and cancellation events are never dropped.

## Cache Configuration

Fields:

- `policy`: `auto`, `only`, `refresh`, or `off`.
- `ttl_grades_seconds`
- `ttl_assignments_seconds`
- `ttl_announcements_seconds`
- `ttl_files_seconds`
- `stale_allowed`
- `stale_marker_enabled`
- `collected_at_required`
- `write_enabled`

Default TTL is 14400 seconds, which is 4 hours. Stale behavior must be explicit
per command category. When stale data is displayed, output must show a stale
marker and the data collection time.

## Cron Configuration

Fields:

- `cron_safe`: boolean.
- `lock_policy`: `none`, `global`, `profile`, or `command`.
- `lock_timeout_ms`.
- `prompt_policy`: `fail`, never prompt.
- `output_default_sink`.
- `log_default_sink`.
- `http_total_timeout_ms`.
- `retry_count`.

When `cron_safe` is true, the runtime should reject settings that require a
terminal or interactive prompt.

## Example Shape

This is illustrative config shape, not a required final syntax:

```text
[output]
format = json
sinks = file
path = /home/user/lms/grades.json
ascii_only = true

[log]
sink.0.type = stderr
sink.0.level_min = warning
sink.1.type = append_file
sink.1.path = /home/user/.local/state/yavtop/yavtop.log
sink.1.level_min = info

[color]
enabled = auto
no_color = true

[http]
connect_timeout_ms = 5000
tls_timeout_ms = 5000
first_byte_timeout_ms = 10000
body_idle_timeout_ms = 10000
total_timeout_ms = 30000
retry_count = 2
network_worker_count = 4
http_global_inflight_max = 8
http_per_host_inflight_max = 4

[event_loop]
event_tick_events_max = 128
event_wait_ms_max = 50
loader_progress_coalesce_ms = 100
loader_shutdown_timeout_ms = 5000

[cache]
ttl_grades_seconds = 14400
ttl_assignments_seconds = 14400
ttl_announcements_seconds = 14400
ttl_files_seconds = 14400
stale_marker_enabled = true
collected_at_required = true

[feature]
usage_stats = false
server_side_flags = false

[cron]
cron_safe = true
lock_policy = profile
lock_timeout_ms = 0
```

## Tests

Required tests:

- Config merge order.
- CLI overrides config.
- Unknown config keys produce warning logs on every run.
- Output routed to configured file.
- Output tee writes identical records to multiple sinks.
- Logs route to multiple sinks by level.
- Logs use POSIX/syslog severity order.
- Unsafe stdout mixing rejected by default.
- `no_color` disables CLI color.
- JSON output disables color.
- Cron-safe config rejects prompt-requiring commands.
- HTTP timeout config validates nonzero bounded values.
- HTTP worker and in-flight caps validate nonzero bounded values.
- Default HTTP total timeout is 30000 ms.
- Event-loop wait and tick budgets validate bounded values.
- Default cache TTL is 14400 seconds.
- Stale output includes stale marker and `collected_at`.
